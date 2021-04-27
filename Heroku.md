```
% heroku login
 
% sudo xcode-select --switch /Applications/Xcode.app
  
% pip3 install gunicorn
   
% gunicorn SQS_COE.wsgi

% touch Procfile
	 
web: gunicorn SQS_COE.wsgi
	 
% heroku local
	  
	  
% pip3 freeze > requirements.txt
	 
% git add .
	  
% git commit -m "Added Procfile and requirements.txt"
	   
% git push heroku master

% heroku open
```