1. Check if you have installed all packages from requirements.txt
2. Run the project with `python manage.py runserver_plus localhost:8000 --cert-file localhost.crt`
3. If you work with linux you should follow these steps
*     sudo apt install mkcert libnss3-tools
*     mkcert -install
*     the next step is to restart your browser and you can use a command from the second step and check our project https://localhost:8000/.
4. If you work with windows after running a command from the second step you should open our site `https://localhost:8000/`, then you will see a warning message due to "Connection is not private". You can visit the project using the link at the bottom of this message.