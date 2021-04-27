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

## References:
1. https://www.analyticsvidhya.com/blog/2020/10/step-by-step-guide-for-deploying-a-django-application-using-heroku-for-free/
1. https://stackoverflow.com/questions/49331263/deploy-django-app-on-heroku-has-error-disallowedhost-at-invalid-http-host-hea

