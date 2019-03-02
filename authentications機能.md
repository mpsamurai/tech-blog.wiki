※ mac local動作確認

- 環境変数はmanage.py同階層に .envファイル作成し変数登録[登録方法](https://github.com/mpsamurai/tech-blog/wiki/%E7%92%B0%E5%A2%83%E5%A4%89%E6%95%B0)


```
$ git clone リポジトリ
$ git checkout teraoka
$ cd tech_blog
$ virtualenv venv
$ source venv/bin/activate
$ pip install -r requirements.txt
$ python manage.py makemigrations
$ python manage.py migrate
$ python manage.py createsuperuser
(この時点で登録Eメールはユニークにしているので、適当なメールを登録）
$ python manage.py runserver
```

現在登録しているメール送信方法は、  
AWS-SESのサンドボックスに登録済みのメールアドレスのみに送信可能にしています。  
また、ハードコードしてしまっていますが送信用メールアドレス  
from_email = "test@verification-domain.com"  
決まり次第、変更予定  
  
URL：http://127.0.0.1:8000