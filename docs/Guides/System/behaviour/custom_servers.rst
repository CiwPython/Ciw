=============================
Servers With Different Speeds
=============================

In this example we will give servers an attribute of their own, so that some servers work faster than others.
We do this by writing a new :code:`Server` class and passing it to the Simulation with the :code:`server_class` keyword.

Consider a help desk with three members of staff. Customers arrive at a rate of 2 per minute.
A typical member of staff serves at a rate of 0.6 per minute, but Server 1 is experienced and works twice as fast as the others.

First create a :code:`StaffMember` class that inherits from :code:`ciw.Server`.
Ciw creates servers by passing in the node they belong to, an ID number, and a start date, so the new :code:`__init__` method must accept the same arguments and pass them on to the parent class.
It then gives the server a :code:`speed` based on its ID number::

    >>> import ciw

    >>> class StaffMember(ciw.Server):
    ...     def __init__(self, node, id_number, start_date=0.0):
    ...         super().__init__(node, id_number, start_date)
    ...         self.speed = 2.0 if id_number == 1 else 1.0

By the time a service time is sampled the customer has already been attached to a server, available as :code:`ind.server`.
So a custom distribution can sample a service time as usual and divide it by that server's speed::

    >>> class SpeedAdjusted(ciw.dists.Exponential):
    ...     def sample(self, t=None, ind=None):
    ...         return super().sample(t, ind) / ind.server.speed

Now create the network::

    >>> N = ciw.create_network(
    ...     arrival_distributions=[ciw.dists.Exponential(rate=2.0)],
    ...     service_distributions=[SpeedAdjusted(rate=0.6)],
    ...     number_of_servers=[3]
    ... )

and tell Ciw to use :code:`StaffMember` for every server by using the :code:`server_class` keyword.
We'll simulate an eight hour shift::

    >>> ciw.seed(0)
    >>> Q = ciw.Simulation(N, server_class=StaffMember)
    >>> Q.simulate_until_max_time(480)

The servers at the node are now :code:`StaffMember` objects, each with their own speed::

    >>> [(s.id_number, s.speed) for s in Q.nodes[1].servers]
    [(1, 2.0), (2, 1.0), (3, 1.0)]

Each data record notes which server served the customer, so we can count how many customers each member of staff served.
The experienced server got through roughly twice as many as each of the others::

    >>> recs = Q.get_all_records()
    >>> [len([r for r in recs if r.server_id == i]) for i in [1, 2, 3]]
    [484, 226, 259]

Servers that are added during the simulation, for example by a server schedule, are created with the same class, so they would get a speed too.
