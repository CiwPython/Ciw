=============================
Customers With Own Attributes
=============================

In this example we will give each customer an attribute of their own, and let that attribute drive their service time.
We do this by writing a new :code:`Individual` class and passing it to the Simulation with the :code:`individual_class` keyword.

Consider a supermarket with a single checkout. Customers arrive at a rate of 0.4 per minute, and each one is carrying a basket of somewhere between 1 and 20 items.
Scanning takes 0.1 minutes per item, plus 0.5 minutes to pay, so a customer's service time depends entirely on the size of their basket.

First create a :code:`Shopper` class that inherits from :code:`ciw.Individual`.
Its :code:`__init__` method calls the parent's :code:`__init__` and then picks the size of the basket.
Using Python's :code:`random` module here means that :code:`ciw.seed` still controls the results::

    >>> import ciw
    >>> import random

    >>> class Shopper(ciw.Individual):
    ...     def __init__(self, *args, **kwargs):
    ...         super().__init__(*args, **kwargs)
    ...         self.items = random.randint(1, 20)

Ciw passes the individual being served to the :code:`sample` method of the service distribution, so a custom distribution can read the new attribute::

    >>> class PerItemService(ciw.dists.Distribution):
    ...     def sample(self, t=None, ind=None):
    ...         return 0.5 + 0.1 * ind.items

Now create the network as usual::

    >>> N = ciw.create_network(
    ...     arrival_distributions=[ciw.dists.Exponential(rate=0.4)],
    ...     service_distributions=[PerItemService()],
    ...     number_of_servers=[1]
    ... )

and tell Ciw to create every customer as a :code:`Shopper` by using the :code:`individual_class` keyword.
Note that this takes the class itself, not an instance of it.
We'll simulate an eight hour day::

    >>> ciw.seed(0)
    >>> Q = ciw.Simulation(N, individual_class=Shopper)
    >>> Q.simulate_until_max_time(480)

The individuals that have left the system are kept at the exit node, :code:`Q.nodes[-1]`, and they still carry their :code:`items` attribute.
Comparing this with the service time in each customer's data record shows the service times followed the basket sizes::

    >>> shoppers = Q.nodes[-1].all_individuals
    >>> len(shoppers)
    188
    >>> [(s.items, round(s.data_records[0].service_time, 2)) for s in shoppers[:5]]
    [(14, 1.9), (17, 2.2), (10, 1.5), (12, 1.7), (7, 1.2)]

So customers with small baskets were served much faster than those with full ones::

    >>> small = [s.data_records[0].service_time for s in shoppers if s.items <= 5]
    >>> full = [s.data_records[0].service_time for s in shoppers if s.items >= 16]
    >>> round(sum(small) / len(small), 2)
    0.79
    >>> round(sum(full) / len(full), 2)
    2.32
