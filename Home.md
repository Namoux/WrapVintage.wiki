
## ⚙️ Installation du projet

### Prérequis
- Node.js (sudo apt install nodejs npm)
- Angular CLI (npm install -g @angular/cli)
- MariaDB 

### Backend
```bash
cd backend
npm install
npm start 
```

### Frontend
```bash
cd frontend
npm install
ng serve
```

### Stripe Webhook en local
```bash
stripe listen --forward-to localhost:4004/api/stripe/webhook
```
