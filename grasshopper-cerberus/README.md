Grasshopper Cerberus
====================

Summary
-------

This is a development board that links 3x nRF9151 to a single controller (an nRF54LM20B).

Like the [Nymph](../grasshopper-nymph/README.md) but bigger,
it can be used standalone, or with optional pin headers, or soldered onto a larger PCB as a module.

Components
----------

Hardware is described in [`./hardware/`](./hardware/).

Software is under development.

Goals and purpose
-----------------

Being a development board, this hardware not built for any single purpose.

It does come with some power- and battery management to facilitate testing of the radio components in outdoors areas.

The choice of three radios was influenced by several possible applications,
some of which are mutually exclusive (at least at a single point in time).

* Easier mesh setup.

  Having separate radios allows one to run just in a PT role,
  and one to run in an FT role,
  without the need for the FT to consider its upstream in its scheduling.

  In particular, this should allow running a mesh network using the Nordic MAC layer.

  This also enables make-before-break mobility of forwarding nodes.

* Larger bandwidth.

  Independent radios can work on different channels, using more bandwidth at the same time.

  With suitable load balancing, this might allow trunking in point-to-point or star topologies;
  when using the mesh mode above, it allows a forwarding board to use effectively do full-duplex transmission.

* Better resource planning.

  A dedicated radio can keep scanning other channels to find options for switching,
  even while one radio is completely busy utilizing an existing channel.

* Working around Nordic MAC limitations:

  * The MAC implementation layer is limited in that device in FT mode can only either run encrypted or unencrypted traffic;
    it does not cater for unassociated unencrypted traffic in parallel with encrypted traffic.
    One radio can be dedicated to running an unencrypted network,
    over which devices can be onboarded (e.g. using EDHOC, or possibly EAP-TLS) and provisioned with link-layer keys for the encrypted network.

  * The MAC implementation does not provide the clock-cycle-accurate time stamps for incoming or outgoing data that the PHY layer access gives.

    Having a radio that can listen in to ongoing communication and then line them up on a time axis allows clock synchronization across devices even when they use the Nordic MAC layer.

Extensibility
-------------

The board has 6 pins routed out that can be used for a high-speed SPI bus
(or as a UART, or with other mechanisms).
Those pins can be connected to external devices such as
sensors (e.g. audio), actuators (e.g. servo motors), communication modules (e.g. DMX, Ethernet, LoRa)
to be used by an application.

Those pins can be used either with pin headers or using the SOM-style edge connectors.

Beyond that,
users are encouraged to use the [permissive license](../README.md#License) of the project,
and build cerberus variants, possibly removing one or two of the radio modules,
that have their favorite chips on board.
