* creating a mysql entry follows atomicity
but for updating a entry it first fetches the enttry and update it in memory and saves again
so while creating no one can us that entry... but while updating during fetching anyone can use it
so we need a lock ( can be done by using redis )
