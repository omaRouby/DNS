
---

# HTTPS Setup Documentation

Project: **Lengo AWS Migration**

Region: **eu-central-1 (Frankfurt)**

Architecture:

```text
Internet
   ↓
AWS WAF
   ↓
Application Load Balancer (HTTPS)
   ↓
EC2 Instance (HTTP)
   ↓
Nginx
   ↓
NodeJS Applications
```

SSL/TLS will be handled by **AWS Certificate Manager (ACM)** at the **ALB level**, not on the EC2 server.

---

# 1️⃣ Domains to Configure

The following domains will require certificates:

```text
api.leango.app
inspection.leango.app
inspection-api.leango.app
wms.leango.app
e.and.t.leango.app
```

---

# 2️⃣ Request SSL Certificate (AWS Certificate Manager)

Go to:

```text
AWS Console → Certificate Manager
```

Click:

```text
Request certificate
```

Choose:

```text
Request a public certificate
```

Add the domains:

```text
api.leango.app
inspection.leango.app
inspection-api.leango.app
wms.leango.app
e.and.t.leango.app
```

Validation method:

```text
DNS validation
```

Click:

```text
Request
```

---

# 3️⃣ Validate Certificate via GoDaddy DNS

ACM will generate **CNAME records** similar to this:

```text
Name:
_abc123.api.leango.app

Value:
_xyz456.acm-validations.aws
```

Login to:

```text
GoDaddy → DNS Management
```

Add the **CNAME records exactly as provided by ACM**.

Wait about:

```text
2 – 5 minutes
```

Certificate status will change to:

```text
ISSUED
```

---

# 4️⃣ Configure HTTPS Listener on ALB

Go to:

```text
EC2 → Load Balancers
```

Select:

```text
lengo-prod-alb
```

Open:

```text
Listeners and rules
```

Click:

```text
Add listener
```

Configure:

```text
Protocol: HTTPS
Port: 443
```

Choose certificate:

```text
Select from ACM
```

Attach the certificate created earlier.

Forward requests to:

```text
Target Group: lengo-prod-tg
```

Click:

```text
Save
```

---

# 5️⃣ Configure HTTP → HTTPS Redirect

Edit the existing **HTTP listener (port 80)**.

Change default action to:

```text
Redirect
```

Configuration:

```text
Protocol: HTTPS
Port: 443
Status Code: 301
```

Result:

```text
http://api.leango.app
→ automatically redirects to
https://api.leango.app
```

---

# 6️⃣ Security Group Verification

### ALB Security Group

Allow inbound:

```text
HTTP  80   0.0.0.0/0
HTTPS 443  0.0.0.0/0
```

### EC2 Security Group

Allow inbound:

```text
HTTP 80  Source: ALB Security Group
```

No public access to EC2.

---

# 7️⃣ Nginx Configuration on EC2

SSL should **NOT** be configured in Nginx.

Example configuration:

```nginx
server {

    listen 80;
    server_name api.leango.app;

    location / {

        proxy_pass http://127.0.0.1:4040;

        proxy_http_version 1.1;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';

        proxy_set_header Host $host;

        proxy_set_header X-Real-IP $remote_addr;

        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_set_header X-Forwarded-Proto $scheme;

    }
}
```

Enable configuration:

```bash
sudo ln -s /etc/nginx/sites-available/lengo-apps /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

---

# 8️⃣ DNS Routing to AWS

Once HTTPS is ready, update GoDaddy DNS.

Example:

```text
api.leango.app → ALB DNS
inspection.leango.app → ALB DNS
```

Example ALB DNS:

```text
lengo-prod-alb-123456.eu-central-1.elb.amazonaws.com
```

---

# 9️⃣ Final Request Flow

After configuration:

```text
User
 ↓
https://api.leango.app
 ↓
AWS WAF
 ↓
Application Load Balancer (SSL termination)
 ↓
EC2 :80
 ↓
Nginx
 ↓
NodeJS Application
```

---

# 🔐 Benefits of This Architecture

• Centralized SSL management
• No Certbot or server certificate renewals
• Simplified EC2 configuration
• Easier scaling with additional instances
• AWS best-practice design

---

# 📌 Operational Notes

Do **NOT install certbot** on EC2.

SSL must be managed by:

```text
AWS Certificate Manager
```

Certificate renewals will be **handled automatically by AWS**.

---
