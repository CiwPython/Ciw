====================
Counting Late Orders
====================

In this example we will collect a statistic while the simulation is running, as each customer leaves the system.
We do this by writing a new :code:`ExitNode` class and passing it to the Simulation with the :code:`exit_node_class` keyword.

Consider a bakery that takes orders at a counter and then bakes them in an oven, one order at a time.
Orders arrive at a rate of 0.5 per minute, taking an order happens at a rate of 1 per minute, and baking at a rate of 0.6 per minute.
The bakery promises that every order will be ready within 15 minutes of arriving, and wants to know how often it breaks this promise.

First create a :code:`LateOrderCounter` class that inherits from :code:`ciw.ExitNode`.
Every individual that leaves the system is passed to the exit node's :code:`accept` method, so we can check each one there before calling the parent's :code:`accept`::

    >>> import ciw

    >>> class LateOrderCounter(ciw.ExitNode):
    ...     def __init__(self, target=15):
    ...         super().__init__()
    ...         self.target = target
    ...         self.late_orders = 0
    ...
    ...     def accept(self, next_individual, completed=True):
    ...         arrived = next_individual.data_records[0].arrival_date
    ...         left = next_individual.data_records[-1].exit_date
    ...         if completed and left - arrived > self.target:
    ...             self.late_orders += 1
    ...         super().accept(next_individual, completed)

Note that the time in the system is read from the individual's data records: the first record holds the date they arrived at the counter, and the last record holds the date they left the oven.
By the time an individual reaches the exit node, attributes such as :code:`next_individual.exit_date` have already been reset, and :code:`arrival_date` only refers to the last node visited.

Ciw creates the exit node without any arguments, so any new arguments of :code:`__init__` need default values, like :code:`target` here.

Now create the network::

    >>> N = ciw.create_network(
    ...     arrival_distributions=[ciw.dists.Exponential(rate=0.5), None],
    ...     service_distributions=[ciw.dists.Exponential(rate=1.0),
    ...                            ciw.dists.Exponential(rate=0.6)],
    ...     routing=[[0.0, 1.0],
    ...              [0.0, 0.0]],
    ...     number_of_servers=[1, 1]
    ... )

and tell Ciw to use the new exit node by using the :code:`exit_node_class` keyword.
We'll simulate an eight hour day::

    >>> ciw.seed(0)
    >>> Q = ciw.Simulation(N, exit_node_class=LateOrderCounter)
    >>> Q.simulate_until_max_time(480)

The exit node is the last node in :code:`Q.nodes`, and it now holds our count alongside the usual totals::

    >>> exit_node = Q.nodes[-1]
    >>> exit_node.number_of_completed_individuals
    238
    >>> exit_node.late_orders
    78

So around a third of the orders took longer than 15 minutes.
