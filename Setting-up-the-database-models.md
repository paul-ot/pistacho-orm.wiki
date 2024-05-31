# How to setup Pistacho ORM models in your proyect?

Setting up Pistacho models is as easy as creating a new class and extending it from the `pistacho.Model` class.

```python
from database.model import Model


class Person(Model):
    def __init__(self, **kwargs):
        super().__init__(**kwargs)

```

In the above example we create a `Person` class who will be associated to the `people` table.

You don't need anymore to start querying to the database using Pistacho ORM :)

Enjoy it!