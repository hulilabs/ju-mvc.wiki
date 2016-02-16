## Content
* [What is a middleware?](#what-is-a-middleware)
* [What does this library do?](#what-does-this-library-do)
* [Phases and Sub-phases](#phases-and-sub-phases)
* [How to create a Middleware](#how-to-create-a-middleware)
  * [ 1. Create the middleware object](#1-create-the-middleware-object)
  * [ 2. Add the middleware](#2-add-the-middleware)
* [How to add a default phase](#how-to-add-a-default-phase)
* [How to add a custom phase](#how-to-add-a-custom-phase)
* [How to integrate the new phases](#integrate-the-middleware)


## What is a middleware?

A middleware is any number of functions that are invoked before, after o during a phase in a software layer.

## What does this library do?

* Provides the facility to add middlewares to any phase and sub-phases.
* It executes all the middlewares linked to each phase.
* On each phase executes an array of functions or promises in sequential order passing each result to the next function.


## Phases and Sub-phases

**Phases** : Right now the middleware only support the 'route' phase. But just modifying the phases object you can create new phases. Check this documentation for it: @TODO link to the How to add a new phase.

**Sub-phases** : For each phase there are three sub-phases:

  1. **before**: It executes the middleware before the selected phase, for example if you want to execute the middleware before the given phase.
  2. **during**: It executes the middleware during the selected phase. DEFAULT sub-phase when it is not provided
  3. **after**: It executes the middleware after the selected phase. 



## How to create a Middleware

### 1. Create the middleware object.

Basically a Middleware is an object with two main functions:

* run(): preferably a promise but it could be a function, that will be executed in the middleware service in the given phase.
* errorHandler(): this is optional, this function will be executed if the run function fails.
  **important**, if an error occurs and: 
  - if the errorHandler is not defined, the execution of all the middlewares will be stopped and will return an error.
  - if the errorHandler throws an error, the execution of all the middlewares will be stopped and will return an error.
  - if the errorHandler doesn't throw an error and returns a value, the execution of the middlewares will continue. This give us the availability to recover of the error and continue with the flow.


for example:

This is the authentication middleware defined in ju-shared/jwt/auth-provider :  
  

```javascript
{
    var _self = this;
    var Middleware = {};

    /**
     * Defines and returns a promise that validates the authentication
     * @param {Object }controllerInfo - controller/route information
     * @returns {Promise}
     */
   Middleware.run = function (controllerInfo) {
        return new Promise(function(resolve, reject) {
            if (!controllerInfo.needAuthentication || (controllerInfo.needAuthentication && _self.isTokenValid())) {
                resolve(true);
            }
            else {
                reject(new Error(ERROR_INVALID_TOKEN));
            }
        });
    };


    /**
     * Redirects to opts.redirectURL when the authentication fails
     * @param {Error}
     */
    Middleware.errorHandler = function (error) {
        log('AuthProvider: Error handled, token invalid, redirect to login page '+ _self.redirectURL);
        window.location.href = _self.redirectURL;
        throw error;
    };

    return Middleware;
}

```

### 2. Add the middleware

  1. Make sure the middleware is already instanciated.
  2. Call the add function with the middleware object, the phase and sub-phase where you want to execute it.

```javascript
 /** Adding middleware to handle authentication **/
 middleware.add(newMiddlewareObject, Middleware.PHASES.ROUTE, Middleware.SUBPHASES.BEFORE);
```
## How to add a default phase

**Update the PHASE object**

Add a new key/value to the PHASES object:

```javascript
Middleware.classMembers({
		/**
		 * @constant {Object} PHASES - enum to define all the phases
		 */
		PHASES : {
			ROUTE : 'route'
		},

```

## How to add a custom phase

**Use the addPhase method.**

```javascript

var customPhase = {
    name : 'render',
    subPhases : ['subPhase1', 'subPhase2']
};

middleware.addPhase(customPhase);

```

## Integrate the middleware

Integrate the middleware in the code to execute the phase in the desired place or moment.

for example:

```javascript
middleware.run(Middleware.PHASES.ROUTE, Middleware.SUBPHASES.BEFORE, params, function onSuccessCallback(result) { }, function onErrorCallback(result) { });
```

The callback functions are optional.