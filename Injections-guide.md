## Injections as you may know them

While working with Bluefire, you will see, that nearly everything is done by injections. This is because it's a way around of global variables (which we don't want in OOP). All what you need to do to inject some variable is to give it's name into your injected function.

## Injecting in Bluefire

Let's assume, you have created two models: _CatModel_ and _CarModel_ and now, you want to use them in your controller. You can simply do that by _injecting_ these models into your controller. Let's call the controller _AnimalController_:

```coffee
module.exports = class AnimalController
  constructor: (CatModel, CarModel) ->
    @Cat = CatModel
    @Car = CarModel
```

> Note: Don't use coffeescript shorthand this(@) in constructor method arguments. Names must be exact

Now you have correctly injected controller with two models. You can simply try them in some of your actions:

```coffee
  meow: () ->
    @Cat.create({ name: "Dr. Meow" }).exec (err, drmeow) ->
      console.log("We just created Dr. Meow!")
```

> Note: Controllers are not only place where you can inject. See documentation of exact modules

So the final code of AnimalController will look like this:
```coffee
module.exports = class AnimalController
  constructor: (CatModel, CarModel) ->
    @Cat = CatModel
    @Car = CarModel

  meow: () ->
    @Cat.create({ name: "Dr. Meow" }).exec (err, drmeow) ->
      console.log("We just created Dr. Meow!")
```