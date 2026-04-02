# Deployments notes 

## Env vars

* `app.config['SECRET_KEY'] = os.environ.get('FLASK_KEY')`
* `app.config['SQLALCHEMY_DATABASE_URI'] = os.environ.get('DATABASE_URL')`

