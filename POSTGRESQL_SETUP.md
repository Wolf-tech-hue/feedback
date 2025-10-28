# PostgreSQL Setup Guide

## Quick Setup Options

### Option 1: Local Development with Docker (Easiest)

1. **Install Docker Desktop** (if not already installed)
   - Windows: https://www.docker.com/products/docker-desktop/
   - Mac: https://www.docker.com/products/docker-desktop/
   - Linux: https://docs.docker.com/engine/install/

2. **Run PostgreSQL in Docker**
   ```bash
   docker run --name feedback-postgres -e POSTGRES_PASSWORD=password -e POSTGRES_DB=feedbackdb -p 5432:5432 -d postgres
   ```

3. **Set environment variable**
   ```bash
   # Windows PowerShell
   $env:DATABASE_URL="postgresql://postgres:password@localhost:5432/feedbackdb"
   
   # Windows CMD
   set DATABASE_URL=postgresql://postgres:password@localhost:5432/feedbackdb
   
   # Mac/Linux
   export DATABASE_URL="postgresql://postgres:password@localhost:5432/feedbackdb"
   ```

4. **Start your backend**
   ```bash
   cd backend
   npm install
   npm start
   ```

---

### Option 2: Install PostgreSQL Locally

1. **Install PostgreSQL**
   - Windows: https://www.postgresql.org/download/windows/
   - Mac: `brew install postgresql@14`
   - Linux: `sudo apt-get install postgresql postgresql-contrib`

2. **Create database**
   ```bash
   # Login to PostgreSQL
   psql -U postgres
   
   # Inside psql, create database
   CREATE DATABASE feedbackdb;
   \q
   ```

3. **Set DATABASE_URL**
   ```bash
   export DATABASE_URL="postgresql://postgres:yourpassword@localhost:5432/feedbackdb"
   ```

4. **Install dependencies and run**
   ```bash
   cd backend
   npm install
   npm start
   ```

---

### Option 3: Use Cloud PostgreSQL (Free Tiers)

#### **ElephantSQL (Free 20MB)**
1. Go to https://www.elephantsql.com/
2. Sign up for free
3. Create instance
4. Copy the connection string
5. Set as DATABASE_URL

#### **Neon (Free 512MB)**
1. Go to https://neon.tech/
2. Sign up with GitHub
3. Create project
4. Copy connection string
5. Set as DATABASE_URL

#### **Supabase (Free 500MB)**
1. Go to https://supabase.com/
2. Create new project
3. Go to Settings → Database
4. Copy connection string
5. Set as DATABASE_URL

---

## Environment Variables

Create a `.env` file in the `backend` folder:

```env
PORT=5000
DATABASE_URL=postgresql://username:password@localhost:5432/feedbackdb
NODE_ENV=development
```

**Note**: Never commit `.env` file to git! It's already in `.gitignore`.

---

## Testing the Connection

Once your backend is running, test with:

```bash
curl http://localhost:5000/api/health
```

Should return: `{"status":"ok","message":"Server is running"}`

---

## Troubleshooting

### Connection refused error
- Make sure PostgreSQL is running
- Check if port 5432 is available
- Verify DATABASE_URL is correct

### Authentication failed
- Check username and password
- Verify database exists
- For Docker: default user is `postgres`

### SSL connection error (Production)
- Add `?sslmode=require` to DATABASE_URL
- The server.js already handles this automatically

---

## Migrating from SQLite

If you have existing SQLite data, ris:
1. Export data from SQLite
2. Import to PostgreSQL
3. Or just start fresh (recommended for development)

For production, you may want to migrate old data manually.

