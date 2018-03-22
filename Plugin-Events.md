Plugins can define events or execute code on event.

# Registering a new event

Currently, all events must be registered in plugin.php/umc_plugin_eventhandler function $available_events array.

# Triggering an event
You can trigger any event by simply calling 

`
$my_event_arguments = array(1,2,3);

$ret = umc_plugin_eventhandler('my_event_name', $my_event_arguments );
`
