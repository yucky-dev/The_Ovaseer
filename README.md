# The_Ovaseer
The law must prevail
# The Ovaseer 🗃️

**Immutable Audit Record Archive**

Store your audit reports, medical records, and compliance documents in a place they can never be deleted, altered, or lost. The Ovaseer is a tool for auditors, NGOs, healthcare providers, and compliance teams who need to keep records safe—especially in places where institutions are pressured, governments change, or data just disappears.

Think of it like a time-locked safe for important documents. Once you seal it, only you can open it. And everyone can verify it hasn't been tampered with.

---

## What's Inside?

- [What is this?](#what-is-this)
- [Why you need this](#why-you-need-this)
- [What it does](#what-it-does)
- [How it works](#how-it-works)
- [Get started in 5 minutes](#get-started-in-5-minutes)
- [Using The Ovaseer](#using-the-ovaseer)
- [API (for developers)](#api-for-developers)
- [Security](#security)
- [Deploy it yourself](#deploy-it-yourself)
- [Contributing](#contributing)
- [What's next](#whats-next)
- [License](#license)
- [Get help](#get-help)

---

## What is this?

The Ovaseer is an open-source tool that lets you store audit records and compliance documents in a way that:

✅ **You control the encryption keys** — Nobody can read your records without your permission, not even us  
✅ **Records are permanent** — Once stored, they can't be deleted or altered, even by accident or on purpose  
✅ **No infrastructure headaches** — Works with your own storage backend (S3, local disk, or custom)  
✅ **Costs nothing** — Open source, no subscription fees or vendor lock-in  
✅ **Works everywhere** — Runs on your computer, your clinic, your NGO's network—anywhere with internet

Records are encrypted end-to-end and stored with cryptographic proof that they haven't been tampered with. You choose where they live—your server, your cloud, your local drive.

---

## Why you need this

**The problem:** Right now, if you're an auditor, nurse, or compliance officer in Nigeria, Kenya, Guatemala, or anywhere else, you store your reports in one of three places:

1. **Expensive enterprise software** ($500–$5,000 per month) that locks you in and doesn't work without internet
2. **Cloud services** (Google Drive, AWS) that can be accessed by governments or deleted if your institution gets shut down
3. **Local servers** that can be seized, corrupted, or lost if the power goes out or someone physically destroys them

And here's the real risk: **In high-pressure environments, records disappear.** A clinic documents unsafe practices and the records vanish. An NGO auditor finds corruption and the files are deleted. A journalist stores documents about government abuse and they're confiscated.

**The solution:** The Ovaseer makes your records disappear-proof.

You upload a report. The Ovaseer encrypts it locally (on your computer). The encrypted file gets stored on your infrastructure—a server you control, a storage system you own. Even if someone breaks into your institution or tries to tamper with files, the encrypted record is still there, safe, and you have cryptographic proof it hasn't been changed.

### Who uses this?

- **Independent auditors** who work in unstable environments and need proof that their audit reports existed and weren't tampered with
- **NGO finance teams** managing donor money and needing to prove financial integrity against corruption accusations
- **Healthcare clinics and hospitals** documenting patient safety incidents, sterilization records, and incident reports
- **Journalists and activists** archiving sensitive investigations and testimony

---

## What it does

**Your records stay encrypted** — Only you have the keys. We use military-grade encryption (AES-256), and your encryption key never leaves your computer.

**Nobody can delete or change them** — Once stored, records are locked in place. Even if someone hacks your clinic's server, the original is still there, and you have proof of tampering.

**You can find them instantly** — Search by auditor name, institution, date, or keywords. The tool indexes everything locally so lookups are fast.

**You can prove they exist** — Get cryptographic proof that your file is stored and unchanged. You can show this to anyone as evidence.

**Multiple people can access them** — Manage roles: who can upload, who can read, who can download. Useful for clinics with multiple departments or NGOs with multiple offices.

**Pluggable storage** — Use AWS S3, local disk, MinIO, or any S3-compatible backend. You're not locked into one provider.

**No vendor lock-in** — Open source. You own the code. You can modify it, deploy it anywhere, run it forever without paying fees.

**Works offline-first** — Upload and search work even if internet drops. Changes sync when you reconnect.

---

## How it works

This is the simple version. There are three steps:

### Step 1: You upload a file

You open The Ovaseer on your computer or phone. You pick a PDF or spreadsheet (your audit report, patient record, whatever). You give it some basic info: your name, which clinic or NGO it's from, what kind of document it is.

### Step 2: We encrypt it locally

Before the file leaves your device, The Ovaseer scrambles it with a password only you know. This scrambled version is unreadable to everyone—your storage provider, system admins, governments, hackers. Only someone with your password can unscramble it.

Here's what happens technically:
- You set a master password (like a really strong WiFi password)
- The app turns that into a 256-bit encryption key (that's the "AES-256" part)
- Your file gets scrambled using that key
- The app calculates a fingerprint (hash) proving this is the real file
- The scrambled file is ready to upload

### Step 3: Your storage keeps it forever

The scrambled file gets sent to your storage backend—whatever you configured (AWS S3, your own server, etc.). The file is stored with its fingerprint. If someone later tries to change even one byte, the fingerprint won't match. Everyone can see the file is corrupted.

```
You (plaintext file)
    ↓
Your computer (encrypt it + get fingerprint)
    ↓
Scrambled file + fingerprint
    ↓
Your storage (S3, local, etc.)
```

**When you need it back:**

1. You search for the file in The Ovaseer ("Show me reports from June")
2. You click "Download"
3. The app fetches the scrambled version from storage
4. The app verifies the fingerprint (proves nothing was changed)
5. Your app unscrambles it using your password
6. You get the plaintext file back
7. Nobody else ever saw it (not your storage provider, not admins, not us)

---

## Get started in 5 minutes

### What you need

- A computer with internet (Windows, Mac, or Linux)
- Node.js installed (download at https://nodejs.org)
- A storage backend set up (S3, local disk, or MinIO—we'll explain below)

**Don't have storage set up?** No problem. For testing, The Ovaseer can store files locally on your computer. For production, AWS S3 is easiest ($0.023 per GB per month).

### Install locally

```bash
# 1. Download the code
git clone https://github.com/yucky-dev/The_Ovaseer.git
cd The_Ovaseer

# 2. Install what it needs
npm install

# 3. Start it
npm run dev
```

Open your browser to `http://localhost:5173`. That's it. You're running The Ovaseer. Files store locally by default.

### First time setup

1. **Set your master password** — This is what encrypts your files. Use something strong (at least 12 characters, mix of numbers, symbols, uppercase).
2. **Pick storage** — Local disk (for testing), AWS S3, MinIO, or custom S3-compatible service
3. **Add your storage credentials** — S3 bucket name, API key, endpoint
4. **Create your institution** — Give it a name (e.g., "City Health Clinic").

### Run with Docker (easier for production)

```bash
# Copy the config file
cp .env.example .env.local

# Edit .env.local with your storage details
nano .env.local

# Start it
docker-compose up -d

# It's running at http://localhost:3000
```

### Deploy on your server

See the [Deployment](#deploy-it-yourself) section below for step-by-step instructions for Linux, macOS, and cloud hosting.

---

## Using The Ovaseer

### Uploading a file (the basic way)

1. **Click "Upload"** in the left menu
2. **Drag and drop** your PDF, spreadsheet, or document onto the screen (or click "Select Files")
3. **Fill in the blanks:**
   - Your name (the auditor or person uploading)
   - Which clinic/NGO/organization this is for
   - What kind of document (Medical, Financial, Regulatory, or Other)
   - Any notes (optional)
4. **Type your master password** — This is what scrambles the file
5. **Click "Encrypt & Upload"**
6. Watch the progress bar. Once it's done, your file is stored and you get a fingerprint proving it.

### Finding a file you uploaded

1. **Click "Search"** in the left menu
2. **Use any of these to narrow it down:**
   - Date range ("Files from June")
   - Person's name ("Files from Dr. Smith")
   - Organization ("Files from City Clinic")
   - Document type ("All medical files")
   - Search box ("patient incident")
3. **See results** — The app shows you all matching files with upload dates and sizes
4. **Click a file** to see details, then **"Download & Decrypt"** to get it back as a plaintext file

### Checking that a file really exists and wasn't changed

The Ovaseer can prove to anyone that your file is stored safely and unchanged:

1. **Search for the file** (see above)
2. **Click "Show Fingerprint"**
3. You see the cryptographic fingerprint proving the file is exactly as you uploaded it
4. **Show this fingerprint to anyone** — They can verify it independently

This is useful if someone questions whether you really documented something. You have proof.

### Multiple people accessing the same records

If your clinic has multiple departments or your NGO has multiple offices:

1. **Ask the main admin** to add you as a user
2. **Admin sets your role:** Uploader (can add files), Reviewer (can read), or Manager (can do everything)
3. **You log in** with your credentials
4. **You see only what you should see** — Clinics see their own records, offices see theirs
5. **All searches are within your organization** — No mixing of data

### Uploading lots of files at once

If you have 50 audit reports to upload:

1. **Click "Upload"**
2. **Select multiple files** (Ctrl+Click on Windows, Cmd+Click on Mac, or select from folder)
3. **Fill in the shared info** (same clinic, same date range, same type)
4. **Click "Encrypt & Upload All"**
5. The app processes them in parallel — watch the progress for all files

---

## For developers: API

If you're building your own tool or automating uploads, here's how to talk to The Ovaseer.

### Before you start

Every API call needs a session token. Get one like this:

```bash
curl -X POST http://localhost:5173/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "organization": "City Clinic",
    "username": "audit@cityclinic.org",
    "password": "secure-password"
  }'
```

You get back a token like `eyJhbGciOiJIUzI1NiI...`. Use this token in all your other requests.

### Upload a file

```bash
curl -X POST http://localhost:5173/api/v1/upload \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -F "file=@audit_report.pdf" \
  -F "auditor=John Doe" \
  -F "organization=City Clinic" \
  -F "category=Medical" \
  -F "masterPassword=your-secure-password"
```

Response:
```json
{
  "status": "success",
  "file": {
    "id": "file-123",
    "name": "audit_report.pdf",
    "size": 2048576,
    "fingerprint": "sha256:abc123...",
    "encrypted_at": "2026-05-07T14:32:00Z"
  }
}
```

### Search for files

```bash
curl -X GET "http://localhost:5173/api/v1/search?auditor=John&organization=City&q=patient" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

Results:
```json
{
  "total": 3,
  "files": [
    {
      "id": "file-123",
      "name": "Incident Report - Patient Fall",
      "uploaded": "2026-05-06T14:32:00Z",
      "category": "Medical",
      "size": 2048
    }
  ]
}
```

### Get a file back

```bash
curl -X GET http://localhost:5173/api/v1/retrieve/file-123 \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Master-Password: your-secure-password" \
  -o report.pdf
```

You get the plaintext file.

### Verify a file's fingerprint

```bash
curl -X GET http://localhost:5173/api/v1/verify/file-123 \
  -H "Authorization: Bearer YOUR_TOKEN"
```

Response:
```json
{
  "status": "success",
  "file_id": "file-123",
  "fingerprint": "sha256:abc123...",
  "stored_fingerprint": "sha256:abc123...",
  "verified": true,
  "verified_at": "2026-05-07T14:35:00Z"
}
```

**More details?** See `/docs/api.md` in the repository.

---

## Security

### What actually happens to your data?

**You upload a file:**
1. The Ovaseer scrambles it using your password (on your computer, before sending)
2. The scrambled version goes to your storage (AWS S3, your server, etc.)
3. Your storage can't read it (only encrypted bytes)
4. The original plaintext is deleted from your device

**When you download it:**
1. You ask for the scrambled version from storage
2. The Ovaseer unscrambles it using your password (on your computer)
3. You get the plaintext back
4. Your storage provider never sees the plaintext, ever

**The key point:** Only your password can unscramble the file. We don't have it. Your storage provider doesn't have it. The government can't get it without your password. Even if someone hacks your storage, all they get is scrambled files.

### How strong is the encryption?

We use **AES-256-GCM**, which is what the U.S. military uses for classified documents. If someone had a billion computers and wanted to crack a single file, it would take longer than the universe has existed. Seriously.

### What about my password?

- **Never transmitted** — Your password stays on your device
- **Never stored** — We don't save it anywhere
- **Used once to make keys** — When you log in, your password creates the decryption keys. Then the keys do the work, not the password itself
- **Forgotten at logout** — When you close The Ovaseer, the keys disappear from memory

If you forget your password, you can't recover files. There's no "reset" button. (This is a feature, not a bug—it means nobody can force you to decrypt files.)

### What if my clinic gets hacked?

The attacker finds encrypted files but can't read them. They'd need your master password, which is only in your head (or a secure password manager). They can't decrypt anything.

### What if my storage gets hacked?

Same thing. The attacker gets encrypted blobs. Without your password, they're useless.

### What if someone steals my computer?

Immediately change your master password in The Ovaseer. The files on storage are now locked to your old password. The attacker can't read them even with your computer.

### What about file names and metadata?

File names, dates, and which organization uploaded it are stored in the database. For maximum security, we recommend encrypting this too (optional). Your clinic's secrets stay your clinic's secrets.

### In plain English

- ✅ Your files are encrypted before leaving your device
- ✅ Only you control the encryption key (your password)
- ✅ Your storage provider can't read your files
- ✅ We can't read your files
- ✅ The government would need your password to read your files
- ✅ Once you upload, your files are permanently stored and can't be deleted
- ✅ You can prove a file exists and hasn't been changed

---

## Deploy it yourself

### On your own computer (for testing)

Already covered above—just run `npm run dev`.

### On a Linux server (for your clinic or NGO)

```bash
# 1. SSH into your server
ssh user@your-server.com

# 2. Install Node.js if you don't have it
curl -sL https://deb.nodesource.com/setup_18.x | sudo bash -
sudo apt install nodejs

# 3. Clone The Ovaseer
git clone https://github.com/yucky-dev/The_Ovaseer.git /opt/ovaseer
cd /opt/ovaseer

# 4. Install it
npm install --production

# 5. Set up config
nano .env.local
# Add your storage details (S3, local disk, etc.)

# 6. Start it
npm run build
npm run start
```

It runs on `http://your-server.com:3000`. Use a reverse proxy (see below) to add HTTPS security.

### Storage options

The Ovaseer supports multiple backends:

**Local Disk** (for testing/small deployments):
```env
STORAGE_TYPE=local
STORAGE_PATH=/data/ovaseer-files
```

**AWS S3**:
```env
STORAGE_TYPE=s3
S3_BUCKET=my-audit-bucket
S3_REGION=us-east-1
S3_ACCESS_KEY=your-key
S3_SECRET_KEY=your-secret
```

**MinIO** (self-hosted S3-compatible):
```env
STORAGE_TYPE=s3
S3_ENDPOINT=https://minio.yourcompany.com
S3_BUCKET=audit-records
S3_ACCESS_KEY=minioadmin
S3_SECRET_KEY=minioadmin
```

**Google Cloud Storage**:
```env
STORAGE_TYPE=gcs
GCS_BUCKET=my-audit-bucket
GCS_PROJECT_ID=my-project
GCS_CREDENTIALS=/path/to/credentials.json
```

### Add HTTPS (so it's secure)

```bash
# Install Certbot
sudo apt install certbot python3-certbot-nginx

# Get a free certificate (need a domain name)
sudo certbot certonly --standalone -d yourdomain.com

# Tell Nginx to use it (see Nginx config below)
```

### Using Nginx (recommended for security)

Create a file `/etc/nginx/sites-available/ovaseer`:

```nginx
server {
    listen 443 ssl http2;
    server_name clinic.example.org;

    ssl_certificate /etc/letsencrypt/live/clinic.example.org/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/clinic.example.org/privkey.pem;

    # Add security headers
    add_header Strict-Transport-Security "max-age=31536000" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "DENY" always;

    # Send traffic to The Ovaseer
    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

# Redirect HTTP to HTTPS
server {
    listen 80;
    server_name clinic.example.org;
    return 301 https://$server_name$request_uri;
}
```

Enable it:
```bash
sudo ln -s /etc/nginx/sites-available/ovaseer /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

Now visit `https://clinic.example.org` from anywhere in the world.

### With Docker (even easier)

```bash
# Copy the template
cp .env.example .env.local

# Edit it with your storage settings
nano .env.local

# Start
docker-compose up -d

# Check it's running
docker-compose ps
```

It runs at `http://localhost:3000`.

### Multi-institution deployment

If multiple clinics need to use the same server:

1. Each clinic gets its own `/opt/ovaseer-clinic-name` folder
2. Each has its own `.env.local` with its own storage and encryption setup
3. Each runs on a different port (3001, 3002, etc.)
4. Nginx routes them to different subdomains (clinic1.org, clinic2.org)

---

## Contributing

Found a bug? Have an idea? Want to help?

1. **Report a bug:** Go to https://github.com/yucky-dev/The_Ovaseer/issues and describe what went wrong
2. **Suggest a feature:** Same place—tell us what you want
3. **Write code:** Fork the repo, make changes, send a pull request
4. **Report a security issue:** Email security@yucky-dev.com (don't post it publicly)

### Code style

The project uses ESLint and Prettier. Before submitting:

```bash
npm run lint      # Check style
npm run format    # Auto-fix style
npm test          # Run tests
```

### Project structure

```
The_Ovaseer/
├── src/
│   ├── components/      # React UI components
│   ├── lib/             # Core encryption, database, search logic
│   ├── api/             # API endpoints
│   └── App.jsx
├── tests/               # Test files
├── docs/                # Documentation
├── docker-compose.yml   # Docker setup
└── package.json
```

---

## What's next

### Coming in the next few months

- **Bigger file uploads** — Support files larger than 1GB
- **Batch processing** — Upload 100 files at once automatically
- **SSO login** — Connect to your Google, Microsoft, or Okta account
- **Compliance reports** — Automated audit trails and access logs
- **Mobile app** — Use The Ovaseer on your phone

### Coming later

- **Rich media** — Store images, videos, not just documents
- **Smart backups** — Automatic daily backups to multiple locations
- **Advanced search** — Full-text search inside PDFs and documents
- **Multi-language** — Swahili, French, Spanish, Portuguese, more
- **Integrations** — Connect to Slack, email, Zapier, etc.

---

## License

The Ovaseer is **free and open source**. You can use it, modify it, and share it however you want. The only rule: include a copy of the MIT License when you share it.

In plain English: Do whatever you want, as long as you say where it came from.

---

## Get help

### Documentation

- **Full docs:** https://github.com/yucky-dev/The_Ovaseer/wiki
- **API guide:** https://github.com/yucky-dev/The_Ovaseer/blob/main/docs/api.md
- **How to deploy:** https://github.com/yucky-dev/The_Ovaseer/blob/main/docs/deployment.md
- **Security details:** https://github.com/yucky-dev/The_Ovaseer/blob/main/docs/security.md

### Ask questions

- **GitHub Discussions:** https://github.com/yucky-dev/The_Ovaseer/discussions
- **GitHub Discussions:** See "Q&A" tab for common questions
- **Twitter:** @yucky-dev

### Report bugs

- **GitHub Issues:** https://github.com/yucky-dev/The_Ovaseer/issues

### Report security problems

**IMPORTANT:** Don't post security bugs on GitHub. Email security@yucky-dev.com instead. Describe the issue, and give the author time to fix it before telling anyone else.

### About the author

**Abuo Favour Opiah** — Full-stack developer and systems architect specializing in secure data storage and privacy-preserving tools for underserved communities.

- GitHub: https://github.com/yucky-dev
- Portfolio: https://yucky.dev

---

**Last updated: May 7, 2026**  
**Version: 1.0.0 (MVP)**  
**License: MIT**

---
