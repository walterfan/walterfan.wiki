# Flask FAQ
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