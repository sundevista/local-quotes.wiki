In `1.0.0` plugin got totally new search field (author replacement) that supports some special operators.

### ⭕ All notes selector
Do you want to see any quote of any author? Just use `*` operator and use all random power!

````
```localquote
id DHsh
search *
refresh 1d
```
````

### 📔 Some authors in one search
Do you want to see any quote from two or more authors? Just use `||` to join them!

````
```localquote
id DHsh
search Kamina || Simon
refresh 1d
```
````

````
```localquote
id DHsh
search Kamina || Simon || Yoko || Buta
refresh 1d
```
````