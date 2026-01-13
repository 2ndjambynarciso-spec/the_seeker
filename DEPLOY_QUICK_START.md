# 🚀 AWS Deployment Quick Start

## Prerequisites ✅

1. **AWS CLI installed and configured**
   ```bash
   aws configure
   ```

2. **Docker Desktop running**

3. **AWS Account with billing enabled**

## 🎯 One-Click Deployment

### Windows Users:
```cmd
deploy-to-aws.bat
```

### Mac/Linux Users:
```bash
chmod +x deploy-to-aws.sh
./deploy-to-aws.sh
```

## 📋 What Gets Deployed

- ✅ **Backend API** (FastAPI) → ECS Fargate
- ✅ **Frontend Web** (Next.js) → ECS Fargate  
- ✅ **Database** → RDS PostgreSQL
- ✅ **File Storage** → S3 Bucket
- ✅ **Container Registry** → ECR
- ✅ **Monitoring** → CloudWatch

## 💰 Estimated Cost

**~$44/month** for basic usage (can auto-scale up/down)

## 🌐 Access Your App

After deployment:
1. **API**: `https://your-alb-url.region.elb.amazonaws.com:8000`
2. **Web App**: `https://your-alb-url.region.elb.amazonaws.com:3000`
3. **API Docs**: `https://your-alb-url.region.elb.amazonaws.com:8000/docs`

## 🔧 Custom Domain (Optional)

1. **Buy domain** in Route 53
2. **Create SSL certificate** in Certificate Manager
3. **Update ALB** to use custom domain

## 🆘 Need Help?

- Check `AWS_DEPLOYMENT.md` for detailed instructions
- AWS logs in CloudWatch: `/ecs/thesis-seeker-*`
- Contact AWS Support for infrastructure issues

---
**🎉 Your thesis search app is now running in the cloud!**