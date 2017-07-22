# DRAFT

# Node API
To make Phoenix's backend efficient and to facilitate rapid iteration an internal API was developed called the Node API. Each `Node` is considered a flexible building block that, together with other `Nodes`, create a pipeline tree. 

The API itself is fairly simple. There are two pairs of signals/slots: a fast and slow pair. The fast pair `dataIn/dataOut` pass pointers around with mutexes (along with an enum `DataType`) to allow for thread-safe access to buffers owned by other nodes without having to per-heartbeat heap allocation. The slow pair `commandIn/commandOut` use `QVariant`s to hold information along with an enum `Command`. This is designed to be easier to work with at the cost of performance (how much has not been measured yet).

The most important command is `Heartbeat`. This command will originate from either `PhoenixWindow` or `MicroTimer` at a rate of around 60Hz (ex. 59.94Hz). The core determines the final amount once a game is loaded.

# The Pipeline Tree
A collection of `Nodes` connected together form a pipeline tree. Note that this is a proper tree and not just a DAG. The only constant is that the root of the pipeline tree must be `GameConsole`. The pipeline in use when a game is not running is called the *default pipeline*. When a game is running, this is swapped out (by disconnecting then reconnecting `Nodes`) with a different pipeline known as a *dynamic pipeline*.

# Subtrees
In certain situations it pays to have functionality shared among several `Nodes`. For example, rumble support from SDL requires a handle to call SDL functions. This handle can be instantiated in one `Node` and used *in a particular path* down the rest of the tree, terminating with a `Node` whose job is to destroy the handle when it comes time to do so. In the Libretro pipeline this is implemented like this:

- `SDLManager` creates a haptic (rumble) handle when a controller is connected
- `LibretroRunner` gets this handle along with metadata about the controller at the same time. It can now apply rumble effects to this controller by using the handle it received.
- `SDLUnloader` does nothing unless a controller is disconnected. When one is, it will close the handle. It will not know a controller has been disconnected until *after* `LibretroRunner` has been made aware first, making things thread-safe in all situations.