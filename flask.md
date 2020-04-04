# Flask란?
경량화된 python 웹서버 라이브러리다.

# 사용법
## 기본 형태
server.py
```
from flask import Flask, request
app = Flask(__name__)

@app.route('/')
def index():
	return 'Hello Flask!'

if __name__ == '__main__':
	app.run()
```

## 업로드 파일 저장
client.html
```
<form action ="http://localhost:5000/upload" method="POST" enctype="multipart/form-data">
    <input type="file" name="my_file"/>
    <input type="submit"/>
</form>
```

server.py
```
from flask import Flask, request
from werkzeug import secure_filename
app = Flask(__name__)

@app.route('/upload', methods=['GET', 'POST'])
def upload():
	if request.method == 'POST':
		f = request.files['my_file']
		f.save(secure_filename(f.filename))

	return 'Sucess upload!'

if __name__ == '__main__':
	app.run()
```