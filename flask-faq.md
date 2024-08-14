# Flask FAQ

## Flask migrage got problem: Target database is not up to date.

refer to https://stackoverflow.com/questions/17768940/target-database-is-not-up-to-date

After creating a migration, either manually or as --autogenerate, you must apply it with alembic upgrade head. If you used db.create_all() from a shell, you can use alembic stamp head to indicate that the current state of the database represents the application of all migrations.

```
$ flask db stamp head
$ flask db migrate
$ flask db upgrade
```


## How to declear a form


```python
from flask_wtf import FlaskForm
from wtforms import StringField, SubmitField, SelectField
from wtforms.validators import DataRequired, Email, Length
from wtforms import StringField, URLField, TextAreaField, IntegerField, DateTimeField, BooleanField, FormField, HiddenField
from wtforms.validators import DataRequired, Length, URL, Optional

class CustomerForm(FlaskForm):
    customer_name = StringField('Name', validators=[DataRequired(), Length(max=100)])
    customer_desc = TextAreaField('Comment', validators=[Optional(), Length(max=255)])
    customer_uuid = StringField('Customer UUID', validators=[Optional(), Length(max=36)])
    address = StringField('Address', validators=[Length(max=100)])
    contact = StringField('Contact', validators=[Length(max=100)])
    email = StringField('Email', validators=[Email(), Length(max=120)])
    phone = StringField('Phone', validators=[Length(max=20)])
    success_style={'class': 'btn btn-success', 'style': 'font-size: 1.1em'}
    submit = SubmitField('Save Upgrade', render_kw=success_style)
    danger_style={'class': 'btn btn-danger', 'style': 'font-size: 1.1em'}

```

## how to traverse a list and display them as a table

```

<div  class="container">
      <table class="table table-striped">
        <thead>
            <tr>
                <th scope="col">#</th>
                <th scope="col">name</th>
                <th scope="col">desc</th>
                <th scope="col">password</th>
                <th scope="col">link</th>
                <th scope="col">md5sum</th>

                <th scope="col"><a href="{{ url_for('tool.upload_package') }}">
                    <i class="material-icons">
                        add_circle_outline
                    </i></a>
            </th>
            </tr>
        </thead>
        <tbody>
      {% for package in packages %}

      <tr>
            <td scope="row">{{loop.index}}</td>
            <td>{{ package.package_name }}</td>
            <td>{{ package.package_desc }}</td>
            <td>{{ package.package_pwd }}</td>
            <td>
                <a href="{{ package.download_url }}">link since {{ package.create_time }}
                to {{ package.download_deadline }}</a></td>
            <td>{{ package.md5sum }}</td>
            <td>
              <a href="{{ url_for('tool.delete_package', package_id=package.package_id) }}"
                  class="material-icons">delete</a>
          </td>
        </tr>
      {% endfor %}
    </table>

  </div>
```

## how to pagination in flask page

```
    {% for p in pagination.iter_pages() %}
        {% if p %}
            {% if p == pagination.page %}
            <li class="active">
                <a href="{{ url_for(endpoint, page = p, **kwargs) }}{{ fragment }}">{{ p }}</a>
            </li>
            {% else %}
            <li>
                <a href="{{ url_for(endpoint, page = p, **kwargs) }}{{ fragment }}">{{ p }}</a>
            </li>
            {% endif %}
        {% else %}
        <li class="disabled"><a href="#">&hellip;</a></li>
        {% endif %}
    {% endfor %}
```