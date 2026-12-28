# Django Review Notes: Settings, Models and the ORM


## 1. The settings file

Everything about how a project is configured lives in `settings.py`: which apps are installed, which database to use, where templates are, and how security behaves.

### Secret key

`SECRET_KEY` is a long random string that Django uses to sign data, such as password reset links and session data. A signature lets Django tell whether something was tampered with. Anyone who has the key can forge those signatures, so it shouldn't be committed to Git. Reading it from an environment variable is the usual approach:

```python
SECRET_KEY = os.environ["DJANGO_SECRET_KEY"]
```

### Default apps

A new project starts with six: `admin`, `auth`, `contenttypes`, `sessions`, `messages` and `staticfiles`, all under `django.contrib`. Between them you get an admin panel, user login, sessions, flash messages and static file handling without writing any of it yourself.

There are more that aren't switched on by default, such as `humanize`, `sitemaps`, `sites` and `postgres`. Your own apps and third-party packages go in the same `INSTALLED_APPS` list.

### Middleware

Middleware is code that sits between the web server and your view. Every request passes through it on the way in, and every response on the way out. The order in the list matters. For example, authentication needs the session, so `SessionMiddleware` has to come first.

Some middleware is built in, some comes from third-party packages, and you can write your own. The defaults are:

- `SecurityMiddleware` handles HTTPS redirects and several security headers.
- `SessionMiddleware` enables sessions.
- `CommonMiddleware` does small jobs like adding a missing trailing slash.
- `CsrfViewMiddleware` blocks forged form submissions.
- `AuthenticationMiddleware` puts `request.user` on each request.
- `MessageMiddleware` supports one-time messages.
- `XFrameOptionsMiddleware` stops other sites from framing yours.

### Security issues

**CSRF (Cross-Site Request Forgery).** Say you're logged in to your bank and then open a malicious page. That page submits a form to the bank, and your browser helpfully sends your cookies with it. Django prevents this by requiring a secret token that the attacker's page can't read. In practice, you add `{% csrf_token %}` inside your POST forms.

**XSS (Cross-Site Scripting).** Here an attacker gets their JavaScript to run in someone else's browser, often by posting it as a comment. Django templates escape output by default, which covers most cases. The risk comes back when you use `|safe` or `mark_safe()` on user input, or leave HTML attributes unquoted.

**Clickjacking.** Your site is loaded in an invisible frame on another page, so users click your buttons without knowing it. The `X-Frame-Options` header, which Django sets to `DENY`, tells the browser not to allow this.

**SQL injection.** User input ends up being run as part of a query. The ORM passes values as parameters, so normal queries are safe. If you write raw SQL, pass parameters too and never build the string yourself.

**Other things to check.** Use HTTPS with secure cookies and HSTS, set `ALLOWED_HOSTS`, validate uploaded files, and turn `DEBUG` off in production. Running `python manage.py check --deploy` catches many mistakes. Django 6.0 also added built-in Content Security Policy support, an extra layer against XSS.

### WSGI

WSGI (Web Server Gateway Interface) is the agreed way for a Python web app to talk to a web server. Because both sides follow it, you can run Django under Gunicorn, uWSGI or another server without changing your code. The entry point is in `wsgi.py`. ASGI is the newer, asynchronous version.

## 2. The models file

A model is a Python class that describes a database table. Its attributes become columns.

```python
class Author(models.Model):
    name = models.CharField(max_length=100)

class Book(models.Model):
    title = models.CharField(max_length=200)
    price = models.DecimalField(max_digits=8, decimal_places=2)
    author = models.ForeignKey(Author, on_delete=models.CASCADE,
                               related_name="books")
```

### on_delete=CASCADE

This answers the question "what happens to the books if the author is deleted?" With `CASCADE`, they're deleted as well. If that's too destructive, `PROTECT` blocks the deletion, and `SET_NULL` keeps the books but empties the author field (which then needs `null=True`).

### Fields and validators

Fields decide what kind of data a column holds. The common ones are `CharField`, `TextField`, `IntegerField`, `DecimalField`, `BooleanField`, `DateTimeField`, `EmailField` and `FileField`. Relationships use `ForeignKey`, `ManyToManyField` and `OneToOneField`.

Two options are easy to mix up: `null` is about the database, while `blank` is about form validation.

Validators are functions that reject bad values by raising `ValidationError`. Django ships with ones like `MinValueValidator` and `RegexValidator`, and writing your own takes a few lines. One catch: `save()` doesn't run them. They run through `ModelForm` validation or `full_clean()`.

### Module vs. class

A module is a file. A class is a template for objects defined in code. `models.py` is a module, and `Book` is a class inside it. You import a module, but you create instances of a class.

## 3. The Django ORM

The ORM lets you work with the database using Python instead of SQL.

### Queries in the shell

Open it with `python manage.py shell`, then import your models (`app` stands for your app's name).

```python
from app.models import Author, Book

a = Author.objects.create(name="Asha")
Book.objects.create(title="Django", price=500, author=a)

Book.objects.all()
Book.objects.filter(price__lt=600)
Book.objects.get(title="Django")          # fails unless exactly one match
Book.objects.filter(author=a).update(price=450)
Book.objects.filter(title="Django").delete()
```

QuerySets are lazy, meaning nothing hits the database until you actually use the results.

### Seeing the SQL

```python
print(Book.objects.filter(price__lt=600).query)
```

This is handy for debugging, though the printed SQL may not run as is because values aren't always quoted. For calls like `count()` or `update()`, look at `django.db.connection.queries` with `DEBUG` on.

### Aggregations and annotations

An aggregation boils many rows down to one summary, such as the total price of all books:

```python
Book.objects.aggregate(total=Sum("price"))
```

An annotation attaches a calculated value to each row, such as the number of books per author:

```python
Author.objects.annotate(book_count=Count("books"))
```

`Sum` and `Count` are imported from `django.db.models`.

### Migrations

A migration file records a change to the database structure or data. Editing `models.py` doesn't change the database on its own. `makemigrations` writes down what changed, and `migrate` applies it. Since the files are kept in Git, everyone on the team gets the same schema, and most changes can be rolled back.

### SQL transactions

A transaction groups several statements so they're treated as one job. You finish with `COMMIT` to keep the changes or `ROLLBACK` to discard them. They're described by four properties, known as ACID: atomicity, consistency, isolation and durability.

### Atomic transactions

"Atomic" means all or nothing. Think of a money transfer: taking money from one account without adding it to the other would be a disaster. By default Django commits each query straight away, so related queries should be wrapped in `atomic()`:

```python
# Account is an example model with a balance field
with transaction.atomic():
    Account.objects.filter(pk=1).update(balance=F("balance") - 100)
    Account.objects.filter(pk=2).update(balance=F("balance") + 100)
```

If an error escapes the block, both updates are undone. A real transfer would also check the balance and that both accounts exist. `transaction` comes from `django.db`, and `F` from `django.db.models`.

## References

- [Django security](https://docs.djangoproject.com/en/4.0/topics/security/)
- [Model fields](https://docs.djangoproject.com/en/4.0/ref/models/fields/)
- [Validators](https://docs.djangoproject.com/en/4.0/ref/validators/)
- [WSGI](https://en.wikipedia.org/wiki/Web_Server_Gateway_Interface)