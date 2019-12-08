# Adding custom dictionaries

Custom dictionaries will allow you to translate and localize things like newly added items.

To add a new dictionary, open a folder called "customDictionary" in your game root (data folder), and place a JSON file containing a key-value object where the key is the token and the value is the localized stream.

```
{
  "my_new_item": "This is my new item",
  "another_item": "This is a different item"
  [...]
}
```

Name the file [according to the language ID](https://github.com/PerpetuumOnline/PerpetuumServer/blob/master/src/Perpetuum/CustomDictionary.cs#L18-L36), e.g. "0.json" for English, "1.json" for Hungarian, and so on.