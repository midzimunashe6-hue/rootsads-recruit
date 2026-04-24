# RootsAds Recruit

Public online advertising and merchandiser recruitment platform developed by RootsTech.

## Default login details after seeding

- Super Admin: `admin@rootsads.local` / `Admin@12345`
- Business: `business@demo.local` / `Business@12345`
- Merchandiser: `merch@demo.local` / `Merch@12345`

## Local setup

```bash
cp .env.example .env
npm install
npm run db:init
npm run db:seed
npm start
```

Open: `http://localhost:3000`

## Docker online-style setup

```bash
cp .env.example .env
docker compose up --build
```

Then open: `http://localhost:3000`

## Modules included

- Public advert browsing
- Public merchandiser job browsing
- User registration and login
- Business dashboard
- Business product/service adverts
- Business merchandiser job posts
- Applicant/merchandiser profile
- CV and ID upload
- Job application tracking
- Admin dashboard
- Admin approval/moderation
- Subscriptions and expiry fields
- Audit logs
- Mobile responsive PWA-ready interface

## Production hosting checklist

1. Use Ubuntu VPS.
2. Install Docker and Docker Compose.
3. Point your domain DNS A-record to the VPS IP.
4. Put Nginx Proxy Manager or Nginx in front of the app.
5. Enable HTTPS using Let's Encrypt.
6. Set strong values in `.env`.
7. Replace local upload storage with S3/Cloudinary for large public use.
8. Configure SMTP and Paynow integration in the next release.
