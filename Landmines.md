# Data Connections
* Do not have observable properties.  This was an intentional decision to allow NodeJS developers to use any framework they chose without being forced into using our "poor decisions".
    * That's not entirely true!
    * IsEnabled will emit a 'connectionChange' event.
    * To work around this with KnockoutJS, we use the [Knockout-ES5](https://github.com/SteveSanderson/knockout-es5) library.

      `ko.track(dataConnection);`
    * These are not being properly disabled when using location.reload(), thus connection is still alive.