	1. Install Git
	• When 'Select components', you'd better enable 'Windows Explorer integration'. This option allows you to open git bash by right click in the file explorer.
	2. Create a folder for the project wherever you want in your drive
	3. Set git config
	• Open git bash in the project folder and type
	• git config --global user.name "YOURNAME"
	• git config --global user.email "YOURMAIL@ADDRESS.COM"
	• check by typing
	• git config --global --list
	4. You can find github repo address on Project - Details(not ssh, change to https)
	5. Create a SSH key
	• ssh-keygen -o -t rsa -C "YOURMAIL@ADDRESS.COM" -b 4096
	• You can actually see rsa files are created in User/YOURACCOUNT/.ssh
	6. Copy SSH key and register
	• cat ~/.ssh/id_rsa.pub | clip
	• Go to github page, click your account icon on the right top side
	• Setting - SSH Keys - paste SSH key - Add key
	7. Initialize git
	• git init
	• after this command, you will see (master) is added
	8. Connect github repo
	• git remote add origin https://github.com/Sungmin-Kim-0508/Mocha-Finanace.git
	9. Download master branch file to your local machine
	• For now, there is only README.md in master branch
	• git pull origin master --allow-unrelated-histories
Done