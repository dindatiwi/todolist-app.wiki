# Bugs Fixing
### Three bugs has been found in application code and how to correct them :

## First Bug
> a bug that cause the application not allows to add new todos to the list

Location in `controller.js` _line 95_

```Javascript
Controller.prototype.adddItem = function (title) { }
```

fixed with 

```Javascript
Controller.prototype.addItem = function (title) { }
```

## Second Bug
> a bug that may leads to potential collision between duplicate IDs (ID for new todos has been generated randomly which could leads to create duplicated ID's).

Location in `store.js` _line 84_

```Javascript
var newId = "";
var charset = "0123456789";
for (var i = 0; i < 6; i++) {
  newId += charset.charAt(Math.floor(Math.random() * charset.length));
}
```

fixed with 

```Javascript
var newId = Date.now();
var charset = "0123456789";
for (var i = 0; i < 6; i++) {
  newId += charset.charAt(Math.floor(Math.random() * charset.length));
}
```

## Third Bug
> A missing id of an input tag for the label which is binded together, it preventing the input to work properly

Location in `index.html` _line 16_

```Javascript
<input class="toggle-all" type="checkbox">
<label for="toggle-all">Mark all as complete</label>
```

fixed with 

```Javascript
<input class="toggle-all" id="toggle-all" type="checkbox">
<label for="toggle-all">Mark all as complete</label>
```