Welcome to the 116A wiki!
```
From django.http import HttpResponse
import datetime

def current_datetime(request):
	now = datetime.datetime.now()
	html = “<html><body>It is now %s.</body></html>” % now
	return HttpResponse(html)
```

[[ images/octocat.jpg ]]