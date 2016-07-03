## Publish-Subscribe Implementation

I've implemented the pub-sub pattern in a few of my apps to handle communication between distal components that should not have a direct dependency on each other. A common use for me is with jQuery modal dialogs. Since I don't want view logic in my domain models, I often use pub-sub to communicate with the view-model to open a dialog.

**Example:**
Say I have the following object in my KnockoutJS app:

    var thing = {
        prop1: 'thing',
        openDialog: function(open){
            //open modal dialog
        }
    };

And I have the following view-model:

    var vm = {
        data: ko.observable({}),
        dialogHandler: function(open){
            $('#dialog').dialog(open);
        }
    };

I really don't want to break the rules and have my "thing" object contain view logic such as the jQuery dialog command, so I can us pub-sub to make this happen.

At app load, we need to initialize the pub-sub object. I generally attach this to the highest level app namespace:

    app.koEventBus = new ko.subscribable();

Then I can add a a subscriber to the view-model that calls the handler function: 

    dialogPubSub: app.koEventBus.subscribe(function(open){
        //call handler
        this.dialogHandler(open);
    }, this 'dialogAction')

Now when the "thing" object needs to open the dialog, it can broadcast the the pub-sub topic of 'dialogAction' and pass the predicate 'open' to the view-model handler like this:

        openDialog: function(open){
            //open modal dialog
            app.koEventBus.notifySubscribers(open, 'dialogAction');
        }
