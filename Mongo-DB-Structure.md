In 'epcis' database, we use

'EventData' collection for event data
'MasterData' collection for master data
'Subscription' collection for guaranteeing re-loading previous subscriptions, which are registered before system shutdown.
You can access MongoDB directly for more flexible and advanced usage on the query side.