Plugins can define events or execute code on event.

# Registering a new event

Currently, all events must be registered in plugin.php/umc_plugin_eventhandler function $available_events array.
Further, a plugin registering the event must have the following code in it's declaration array:

    'events' => array(
        'PlayerJoinEvent' => 'umc_lottery_reminder',
    ),


# Triggering an event
You can trigger any event by simply calling 

    $my_event_arguments = array(1,2,3);
    $ret = umc_plugin_eventhandler('my_event_name', $my_event_arguments );`

This will pass the array of arguments to any plugin that registered to the event "my_event_name" and return the results. Since there can be several plugins responding to the event, the return value `$ret` is an array as well.

You can iterate the results to retrieve possible return values. The array elements are not named.
