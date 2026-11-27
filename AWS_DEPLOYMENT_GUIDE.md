# Step-by-Step AWS Deployment Guide (For Non-Programmers)

Welcome to the **ApnaGhar Real Estate Platform** AWS deployment guide. This guide is written in plain English, designed specifically for non-programmers to take you from setting up a brand new AWS account all the way to having your website live on the internet.

---

## Phase 1: Creating Your AWS Account

1. Go to the official [AWS Website](https://aws.amazon.com/).
2. Click **Create an AWS Account** in the top right corner.
3. Enter your email address, choose a password, and give your account a name.
4. Enter your contact information (name, address, phone number).
5. Enter your credit/debit card details for identity verification (AWS requires a payment method, but our setup utilizes free-tier eligible resources and zero AWS storage charges).
6. Complete the phone number verification (SMS or voice call).
7. Choose the **Basic Support (Free)** plan.
8. Once complete, log in to your **AWS Management Console**.

---

## Phase 2: Launching Your Virtual Server (EC2)

An EC2 instance is your virtual computer in the cloud running 24/7.

1. In the top search bar of the AWS Console, type **EC2** and click on the EC2 service.
2. On the EC2 Dashboard, click **Launch instance**.
3. **Name your server**: Type `ApnaGhar-Server`.
4. **Choose an Application and OS Image (AMI)**: Select **Amazon Linux 2023** (Free tier eligible).
5. **Choose Instance Type**: Select **t2.micro** (Free tier eligible).
6. **Create Key Pair (Password for your server)**:
   - Click **Create new key pair**.
   - Name it `apnaghar-key`.
   - Leave settings as RSA and `.pem`.
   - Click **Create key pair** (this will download a file to your computer; keep it safe).
7. **Network Settings (Firewall)**:
   - Check **Allow SSH traffic from** (Anywhere).
   - Check **Allow HTTP traffic from the internet** (Port 80 - crucial for visitors to see your website).
   - Check **Allow HTTPS traffic from the internet** (Port 443).
8. Click **Launch instance** in the bottom right!

---

## Phase 3: Connecting to Your Server

1. On the EC2 dashboard, click **Instances** -> Click your running instance (`ApnaGhar-Server`).
2. Copy your **Public IPv4 address** (e.g., `16.179.143.2`).
3. Open your computer's terminal or PowerShell (Windows) or Terminal (Mac).
4. Connect to your server using SSH (replace `apnaghar-key.pem` with your downloaded key path and `16.179.143.2` with your IP):
   ```bash
   ssh -i "path/to/apnaghar-key.pem" ec2-user@16.179.143.2
   ```
5. Type `yes` when asked if you want to connect. You are now logged into your cloud server!

---

## Phase 4: Automatic 1-Command Deployment

Thanks to our automated setup script, you don't need to write any code or configure servers manually.

1. Once logged into your EC2 terminal (`[ec2-user@ip-... ~]$`), copy and paste this single command and press **Enter**:
   ```bash
   curl -sSL https://raw.githubusercontent.com/nortong123456789-lgtm/Real-Estate-App/main/setup_ec2_scratch.sh | bash
   ```
2. Sit back for about 2 minutes while the script automatically:
   - Installs Docker, Node.js 20, and Nginx.
   - Sets up a 2GB memory swap file.
   - Clones the ApnaGhar repository from GitHub.
   - Builds the backend database container and frontend dashboard.
   - Configures Nginx reverse proxy.

3. When finished, the script will output your **Live Public Website URL**:
   ```
   🎉 DEPLOYMENT COMPLETE! ApnaGhar Platform is Live on EC2!
   Public Web Dashboard: http://16.179.143.2
   ```

---

## Phase 5: Managing Your Platform

- **Access Your Website**: Open `http://16.179.143.2` in any browser or phone.
- **Admin Login**: Click **Log In** -> Username: `admin` / Password: `ApnaGharAdmin2026!`
- **Zero AWS Storage**: Your photos and data are securely stored on Telegram's free global CDN and Pinned Messages ($0 AWS storage cost!).
