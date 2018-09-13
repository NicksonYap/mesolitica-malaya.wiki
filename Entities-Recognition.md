## Models supported

* Multinomial

<a name="describe_entities" href="#describe_entities">#</a> malaya.<b>describe_entities</b>() [<>](https://github.com/DevconX/Malaya/blob/master/malaya/__init__.py "Source")

Will describe entities supported.
```text
OTHER - not related, out of scope
law - documents, law related
location - location, place
organization - Organization, company, government, parties
person - person, group of people, believes, special names
quantity - countable
time - date, day, time
```

<a name="multinomial_entities" href="#multinomial_entities">#</a> malaya.<b>multinomial_entities</b>(<i>string</i>) [<>](https://github.com/DevconX/Malaya/blob/master/malaya/entities.py "Source")

```text
string, a string.
this function will returns list of (word,entity)
```