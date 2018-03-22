Plugins can define events or execute code on event.

# Registering a new event

Currently, all events must be registered in plugin.php/umc_plugin_eventhandler function $available_events array.

# Triggering an event
You can trigger any event by simply calling 

    $my_event_arguments = array(1,2,3);
    $ret = umc_plugin_eventhandler('my_event_name', $my_event_arguments);`

This will pass the array of arguments to any plugin that registered to the event "my_event_name" and return the results. Since there can be several plugins responding to the event, the return value `$ret` is an array as well.

You can iterate the results to retrieve possible return values. The array elements are not named.

# Responding to an event
A plugin responding to the event must have the following code in it's declaration array:

    'events' => array(
        'my_event_name' => 'umc_my_plugin_function',
    ),

So in this example, a plugin which wants to act on the event `my_event_name` will call a function called `umc_my_plugin_function`:

    function umc_my_plugin_function($parameters) {
         // code
         return array(4,5,6);
    }

The above mentioned `$my_event_arguments` will be passed to that function. The function can then return data to the triggering code