# Free Deployment Guide for Morgantown Boosters

This guide will help you deploy your application for free using:
- **Vercel** for the React frontend
- **Render** for the Node.js backend

## Prerequisites
- GitHub account (create at github.com if you don't have one)
- Git installed on your computer

## Step 1: Push Your Code to GitHub

1. Create a new repository on GitHub:
   - Go to https://github.com/new
   - Name it "morgantown-boosters"
   - Make it public
   - Don't initialize with README (we already have one)

2. In your terminal, navigate to the project root:
   ```bash
   cd "c:/xampp/htdocs/Morgantown Boosters/Morgantown Boosters"
   ```

3. Initialize git and push to GitHub:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/morgantown-boosters.git
   git push -u origin main
   ```

## Step 2: Deploy Backend to Render

1. Sign up for Render at https://render.com (use GitHub to sign up)

2. Click "New +" and select "Web Service"

3. Connect your GitHub repository

4. Configure the service:
   - **Name**: morgantown-boosters-backend
   - **Root Directory**: backend
   - **Environment**: Node
   - **Build Command**: `npm install`
   - **Start Command**: `node index.js`

5. Add Environment Variables (click "Advanced"):
   - Add `FRONTEND_URL` with value: `https://your-frontend-url.vercel.app` (update after deploying frontend)

6. Click "Create Web Service"

7. Wait for deployment (takes 2-5 minutes)

8. Copy your backend URL (looks like: https://morgantown-boosters-backend.onrender.com)

## Step 3: Deploy Frontend to Vercel

1. Sign up for Vercel at https://vercel.com (use GitHub to sign up)

2. Click "Add New..." → "Project"

3. Import your GitHub repository

4. Configure the project:
   - **Framework Preset**: Vite
   - **Root Directory**: athletics-boosters
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`

5. Add Environment Variables:
   - Click "Environment Variables"
   - Add `VITE_API_URL` with your Render backend URL (e.g., https://morgantown-boosters-backend.onrender.com)

6. Click "Deploy"

7. Wait for deployment (takes 1-3 minutes)

8. Copy your frontend URL (looks like: https://morgantown-boosters.vercel.app)

## Step 4: Update Backend CORS

1. Go back to Render dashboard
2. Click on your backend service
3. Go to "Environment" tab
4. Add/Update `FRONTEND_URL` with your Vercel frontend URL
5. The service will automatically redeploy

## Step 5: Test Your Deployment

1. Visit your frontend URL
2. Navigate through the pages
3. Test the donation form
4. Login to admin panel (username: admin, password: password)
5. Create a test event

## Important Notes

### Free Tier Limitations:
- **Render**: Your backend will sleep after 15 minutes of inactivity. First request after sleep takes ~30 seconds
- **Vercel**: Generous free tier, no sleep issues
- **Database**: SQLite file will reset on each deployment. For production, consider upgrading to PostgreSQL

### Keeping Backend Awake (Optional):
- Use a service like UptimeRobot (https://uptimerobot.com) to ping your backend every 14 minutes
- This prevents the backend from sleeping

### Security Recommendations:
1. Change the admin password in `backend/index.js` before deploying
2. Use environment variables for sensitive data
3. Consider adding rate limiting and better authentication

## Troubleshooting

### Backend not responding:
- Check Render logs for errors
- Ensure all environment variables are set
- Wait 30 seconds if backend was sleeping

### CORS errors:
- Verify FRONTEND_URL environment variable matches your Vercel URL
- Check browser console for specific error messages

### Database issues:
- Remember SQLite data resets on redeploy
- For persistent data, upgrade to Render's PostgreSQL (free tier available)

## Next Steps

1. **Custom Domain**: Both Vercel and Render support custom domains on free tier
2. **Database Upgrade**: Move from SQLite to PostgreSQL for data persistence
3. **Authentication**: Implement proper JWT authentication
4. **SSL**: Both platforms provide free SSL certificates

## Support

- Vercel Docs: https://vercel.com/docs
- Render Docs: https://render.com/docs
- Report issues: Create an issue on your GitHub repository

---

Congratulations! Your Morgantown Boosters website is now live and accessible worldwide! 🎉