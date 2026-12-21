.. _`service hours`: https://chameleoncloud.org/learn/frequently-asked-questions/#toc-what-are-the-units-of-an-allocation-and-how-am-i-charged-

.. _`Resource Discovery`: https://discover.chameleoncloud.org/

.. _globus: https://www.globus.org/

.. _Chameleon: https://chameleoncloud.org/

.. _InCommon: https://incommon.org/federation

.. _`User Dashboard`: https://chameleoncloud.org/user/dashboard/

.. _`Projects Dashboard`: https://chameleoncloud.org/user/projects/

.. _python-chi: https://python-chi.readthedocs.io/en/latest/

.. _`Bare Metal Experiment Pattern`: https://trovi.chameleoncloud.org/dashboard/artifacts/370ce99a-3e03-43e9-83e3-b61fd9692dc0

.. _`Appliances Catalog`: https://trovi.chameleoncloud.org/dashboard/artifacts?tags=appliance

.. _getting-started:

.. image:: ../_static/imgs/Chameleon_background_transparent.png
   :align: center

----

================
Getting Started
================

**Welcome to the Chameleon testbed! We're excited you're here.**

In this guide, we walk through the core steps of using Chameleon resources:
discovering hardware, making a reservation, configuring your instance, and
connecting to it.

Not sure what Chameleon is? Read our :doc:`about page <../index>` before
continuing.

.. attention::

   **Before you begin**, make sure you have the following:

   - A **Chameleon user account** — see our :doc:`federated authentication
     guide <../user/federation>` to create one
   - Membership in an **active Chameleon project** — see our :doc:`project
     guide <../user/project>` to create a project or join an existing one

   Project setup can take time due to review and approval processes. Complete
   these steps before continuing with this guide.

At the end of this tutorial, you'll have learned how to:

- Find hardware and check when it's available using the `Resource Discovery`_
  page
- Make :doc:`advanced reservations<../technical/reservations/index>` for
  Chameleon resources
- Configure, launch, and connect to an instance running on a bare metal server
- Orchestrate a Chameleon experiment using Jupyter and python-chi_ *(advanced —
  see our* :doc:`companion guide <jupyter-python-chi>` *)*

**Table of Contents**

.. contents:: :local:

Ready to launch your first instance on a Chameleon **bare metal** node? In this
guide, we'll use the graphical user interface (GUI) on the Chameleon_ portal.
You can head there now in a separate browser window
(https://chameleoncloud.org).

Once you've completed this guide, our :doc:`companion guide
<jupyter-python-chi>` walks through the same steps using Jupyter and
python-chi_, Chameleon's Python library for programmatic experiment
orchestration.

.. important::
   **Bare metal** instances are physical servers that you have exclusive access to
   during your reservation. This is different from virtualized clouds, where
   multiple users share the same physical hardware through virtualization
   technologies. Chameleon's bare metal approach provides users with direct access
   to the underlying hardware, allowing for greater customization, performance, and power monitoring.
   Chameleon offers bare metal reservations at |CHI@TACC| (Austin, TX), |CHI@UC| (Chicago, IL), and
   |CHI@NCAR| (Boulder, CO).

   Chameleon also offers a multi-tenant, **virtualized cloud** via |KVM@TACC| (see
   :ref:`kvm`) and **container-based edge** computing via |CHI@Edge| (`docs
   <https://chameleoncloud.gitbook.io/chi-edge/getting-started>`_). See our blog
   for a guide on `choosing between bare metal and virtualized instances
   <https://chameleoncloud.org/blog/2025/10/21/bare-metal-or-kvm-which-should-you-choose-and-when/>`_.

Pick your hardware
-------------------

.. raw:: html

   <a href="https://discover.chameleoncloud.org/" class="portal-btn" target="_blank">Open Resource Discovery →</a>

We'll start on the `Resource Discovery`_ page, which lists every bare metal
node and virtual machine flavor across all Chameleon sites. You can use this page to
explore the nodes we have available, including filtering by and viewing each node's
full specifications. Once you have a node that meets your needs, you can open a
reservation for it.

This guide uses a subset of these features. See our :doc:`Resource
Discovery documentation <../technical/discovery/index>` for a detailed
guide of our reservation cart, generated OpenStack/python-chi commands,
and VM flavors.

.. important::
   Chameleon resources are available *per site*, which means you **must** select
   the correct site to access specific hardware.

   The main Chameleon Infrastructure (CHI) sites are:

   - **Texas Advanced Computing Center (TACC)**: Austin, TX — ``CHI@TACC``
   - **University of Chicago (UC)**: Chicago, IL — ``CHI@UC``
   - **National Center for Atmospheric Research (NCAR)**: Boulder, CO — ``CHI@NCAR``

   By default, Resource Discovery shows all sites side by side, but each reservation is
   made at a single site. For example, ``gpu_v100`` nodes are only available
   at |CHI@UC|. Each node card in Resource Discovery shows the node's site so you can see it
   before you make a reservation.

For this guide we'll use ``compute_cascadelake_r`` nodes, available at both
|CHI@UC| and |CHI@TACC|. They're plentiful and typically reservable on demand,
which makes them a good choice for a first experiment. You can follow the same
steps below to get started with any bare metal hardware on Chameleon -- as a
challenge, try following this guide with a different node that you find on the
`Resource Discovery`_ page.

Step 1: find your node type
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Type ``compute_cascadelake_r`` into the top search bar on the page. The search
is flexible: it matches node types, sites, GPU models, architectures and more.
If you want to specific filter look at the sidebar on the left side of the page.
This sidebar has lots of filters you can explore to narrow down to a specific
node.

Step 2: check availability
~~~~~~~~~~~~~~~~~~~~~~~~~~

Use the sidebar to adjust the top **Availability** dropdown. Set it to
**Available starting now** and set **for at least** to **1 day**. Now
your search only shows nodes that you can reserve right now for at least one
day which is perfect for an on demand reservation

.. figure:: ../_static/imgs/getting_started/resource-discovery-filter.png
   :alt: Resource Discovery filtered to compute_cascadelake_r nodes available now for at least one day
   :align: center

   ``compute_cascadelake_r`` nodes that are available now for at least one day

Refer to the **Availability of Filtered Nodes** panel for a summary of the results
of each site. Each node type has an individual bubble that shows how many of
that node is currently available.

For this case, we are making a reservation that starts right away. But in the future,
you may want to reserve a specific node or specific type of node that is hard to get
on demand. In this case, you should set the sidebar to **Any availability** and click
the **Reservation Calendar** tab just below **Availability of filtered nodes**. This
changes your view to see when each node is available. Other user's reservations show
up as colored bars. You can plan around this reservation schedule and reserve a node ahead
of time so you will have it when you need. This typically matters most when you
need a specific node or a node with popular hardware (like a GPU).

.. figure:: ../_static/imgs/getting_started/resource-discovery-calendar.png
   :alt: Reservation Calendar showing compute_cascadelake_r reservations at CHI@TACC and CHI@UC
   :align: center

   Upcoming ``compute_cascadelake_r`` reservations at each site, month view

Step 3: choose a node
~~~~~~~~~~~~~~~~~~~~~

Below the panel, matching nodes are listed as cards, sorted by soonest
availability. Click a card to open the node's detail
panel. The **Node Info** tab shows the node's full specifications, along
with a chart of its upcoming reservations.

.. figure:: ../_static/imgs/getting_started/resource-discovery-node-info.png
   :alt: Node Info tab for a compute_cascadelake_r node at CHI@TACC
   :figwidth: 80 %
   :align: center

   The Node Info tab for ``c04-18``, a ``compute_cascadelake_r`` node at
   |CHI@TACC|

Keep this panel open. We'll reserve this node in the next section.

My first reservation: reserving a node
---------------------------------------

On Chameleon, you must reserve your resources before you can launch an instance
on them.

Step 1: open the lease form from Resource Discovery
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

In the node's detail panel, open the **Reserve Node** tab. Select **Reserve by
node name**, then the **Horizon** tab, and click **Reserve nodes in Horizon**.

.. figure:: ../_static/imgs/getting_started/resource-discovery-reserve-horizon.png
   :alt: Reserve Node tab with Reserve by node name and Horizon selected
   :figwidth: 80 %
   :align: center

   Open the lease form in the Chameleon GUI with the node name pre-filled.

This opens the **Create Lease** form in the GUI for the node's site, with the
node already filled in. You may have to log in at this point. Any options beyond the
node type need to be filled in at this form, including the start and end date for your
lease.

.. tip::
   In Resource Discovery, the **OpenStack CLI** and **python-chi** tabs generate the same reservation
   as a command you can copy into a terminal or a Jupyter notebook. See our
   :doc:`companion guide <jupyter-python-chi>` for working with python-chi.

Step 2: check your site and project
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Each Chameleon site has its own GUI. Notice that the URL now points to the
node's site (for example, ``chi.tacc.chameleoncloud.org``). The dropdown next
to the Chameleon logo at the top left of the window shows which site and
project you are using.

.. figure:: ../_static/imgs/getting_started/change-site-project-menu.png
   :figwidth: 80 %
   :align: center

   Dropdown menu to change your project and site without returning to the portal

Your lease will belong to the project shown here. If it isn't the project you
want to use, select the right one from the dropdown. If the lease form closes
when you switch, go back to Resource Discovery and click **Reserve nodes in
Horizon** again.

.. important::
   Projects will only appear as an option in this menu if they have a current
   active allocation of compute resources.

   .. figure:: ../_static/imgs/getting_started/experiment-dropdown.png
      :align: center
      :figclass: screenshot

      Select a site from the portal's Experiment menu.

Step 3: fill in the lease form
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Let's go through the lease form.

**General**

.. figure:: ../_static/imgs/getting_started/create-lease-form-general.png
   :figwidth: 80 %
   :align: center

   Specify your lease name and duration.

Give your lease a name (e.g. ``my-first-lease``). For an on-demand lease you
can leave the start time as-is — the form defaults to starting immediately with
a one-day duration. To make an advanced reservation, adjust the start date,
number of days (maximum 7), and end time.

**Hosts**

.. figure:: ../_static/imgs/getting_started/create-lease-form-hosts.png
   :figwidth: 80 %
   :align: center

   The Hosts section with the node name pre-filled from Resource Discovery.

Because you opened the form from Resource Discovery, the Hosts section already
has a resource property filter that matches your node by name (``node_name ==
<your node>``), and the minimum and maximum number of hosts are both set to 1.
You don't need to change anything here.

In general, this section lets you filter by any resource property — node type,
UUID, memory, GPU configuration, and more — to target the hardware you want. If
you open the lease form some other way, this is where you would specify your
node properties (e.g. ``node_type == compute_cascadelake_r``) and the number of
hosts (minimum and maximum).

**Networks**

.. figure:: ../_static/imgs/getting_started/create-lease-form-networks.png
   :figwidth: 80 %
   :align: center

   Select your network reservation options.

You will almost certainly want to reserve a **Floating IP** here. Floating IPs
are publicly routable addresses used to SSH into your instance from the
internet. There is typically no need to reserve more than one per project per
site. If no floating IPs are available in the pool, you can allocate one
ad-hoc from the Floating IPs dashboard after your lease is active.

.. note::
   Reserving a floating IP in the lease form guarantees you receive one. The
   pool can occasionally run dry, so reserving upfront is the safer option.

If your experiment requires an isolated private network across multiple nodes,
check **Reserve Network** as well — but for a single-node first experiment,
this is not necessary.

Step 4: submit your lease
~~~~~~~~~~~~~~~~~~~~~~~~~~

Click **Create**. Your lease will appear on the Leases page with a status of
``PENDING``. Once the scheduler confirms the reservation, it transitions to
``ACTIVE`` and you can launch an instance on that node.

.. figure:: ../_static/imgs/getting_started/leases-pending.png

.. important::
   Do not stack back-to-back reservations to work around the 7-day limit.
   Leases found to be doing this may be deleted. See our `best practices
   <https://www.chameleoncloud.org/learn/frequently-asked-questions/#toc-what-are-the-best-practices-of-chameleon-usage->`_
   for guidance on longer reservations.

My first instance: launching an instance
----------------------------------------

In the following steps, we will walk through how to configure and launch an
instance on hardware we just reserved. In the GUI, this process will feel
similar to the process we just followed to create a new lease. You will specify
your instance details in a form and submit it to the system. Chameleon will
then automatically configure, build, and launch your instance.

.. note::

   Building and launching an instance on bare metal (especially when using beefy
   appliances and images) can take a long time. After creating your instance, **you
   may need to wait for 10 to 20 minutes before the instance will be running**.

To create a new instance, follow the steps below:

Step 1: go to the instances dashboard
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

In the sidebar from your site dasboard, click *Compute*, then click *Instances*

.. image:: ../_static/imgs/getting_started/instances-dashboard.png


Step 2: create a new instance
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Click on the *Launch Instance* button in the toolbar and the *Launch
Instance* wizard will load.

.. image:: ../_static/imgs/getting_started/launch-instance-button.png

Below, we go through each step of the *Launch Instance* form.

**Details**

.. figure:: ../_static/imgs/getting_started/launch-instance-details.png
   :figwidth: 80 %
   :align: center

   Enter the main details about your instance, including which reservation to use.

Give your instance a descriptive name (`my-first-instance`) and a short
description (optional). You will also need to specify the lease that you
will use for this instance. You can select the reservation that you just
created from the dropdown. We can also specify how many instances we want to
launch. The default is one and we have one node so we'll stick with that.

**Source**

.. figure:: ../_static/imgs/getting_started/launch-instance-source.png
   :figwidth: 80 %
   :align: center

   Select your image source.

In the next section, we can configure a source that we will use for our
instance. This can be an image, a snapshotted image, a volume, or some other
appliance. Chameleon staff maintain a set of supported images (identified with
a Chameleon badge in the list); these are also browsable via the `Appliances
Catalog`_ on Trovi. There are also user-uploaded images and appliances. For our
demo, we'll use the supported ``CC-Ubuntu26.04`` image. Scroll down in the list
or type the name of the image in the search bar, find the image, and click the
up-arrow icon next to it to allocate it as the instance source. See
:doc:`../technical/images/index` for full documentation on images and
appliances.

**Networks**

.. figure:: ../_static/imgs/getting_started/launch-instance-networks.png
   :figwidth: 80 %
   :align: center

   Allocate a network.

On the next section, we can allocate a network to provide communication
channels for instances in the cloud. For this guide, we'll use ``sharednet1``,
Chameleon's shared default network — it provides internet connectivity
out of the box and is the simplest option for a first experiment.

``fabnetv4`` is a second shared network specifically for accessing FABRIC
testbed resources and cross-site stitching — see
:doc:`../technical/networks/networks_fabnet` for details.

.. note::
   If you plan to run many instances (for example, a class experiment with
   many students), consider creating a **project network** (an isolated VLAN)
   instead of placing all instances on ``sharednet1``. A project network gives
   your experiment a private broadcast domain while still allowing you to
   assign floating IPs to individual instances for public access. See
   :doc:`../technical/networks/networks_vlan` for details.

**Key Pairs**

.. figure:: ../_static/imgs/getting_started/launch-instance-key-pair.png
   :figwidth: 80 %
   :align: center

   Add a key pair to the instance.

As a final step to create our instance, we can set up a key pair. We **must**
add a key pair if we want to remotely access the instance after it is
running.

.. tip::

   For a **comprehensive walkthrough of setting up a new key pair for Chameleon**,
   see reference `here <https://teaching-on-testbeds.github.io/hello-chameleon/#exercise-create-ssh-keys>`_.

To add a key pair, we can either add a new one using ``Create Key Pair`` and
storing the credentials on our local machine, or import an existing key using
the ``Import Key Pair``. If you have previously uploaded a key pair to Chameleon,
this key pair will appear in the "Available" section below. You can then reuse
that key pair.

Step 3: click launch
~~~~~~~~~~~~~~~~~~~~~

Finally, we are ready to click ``Launch Instance``. Doing so will take us
back to our Instances page, where we should see a new row for the instance that
we just created. We can see most of the important information about our
instance from here. We can also click on the instance name (like with a lease)
to view more details.

.. figure:: ../_static/imgs/getting_started/instance-details.png
   :figwidth: 80 %
   :align: center

The detailed page gives you an overview of the instance. There are also other
options to view logs, open a console (once the instance is running), and more.

First contact: associating an IP address & SSH
----------------------------------------------

Your instance may take approximately ten to fifteen minutes to launch depending
on the node type. The launch process includes powering up, loading the
operating system over the network, and booting up for the first time on a rack
located at one of our hardware sites, depending on where you chose to launch
your instance.

Once the instance is running, we will connect to it from our local computer via
SSH with the key pair that we added during our configuration step. The steps in
the following section will show you how to connect to your instance so you can
start working with the node you reserved.

Step 1: associate an IP
~~~~~~~~~~~~~~~~~~~~~~~

Before you can access your instance, you need to first assign a floating IP
address - an IP address that is accessible over the public Internet. You can do
this from the same GUI dashboard where you made your reservation and launched
your instance.

.. figure:: ../_static/imgs/getting_started/floating_ip_dashboard.png

To associate an IP address with your instance, follow these
steps.

#. Go to the *Floating IP* dashboard by clicking on *Network* and *Floating IPs*
   in the sidebar.

    .. figure:: floating_ip_overview.png
       :alt: The Floating IP dashboard
       :figclass: screenshot

#. Look for a free Floating IP not currently associated to an instance, click the
   *Associate* button for the IP. A dialog will load that allows you to assign a
   publicly accessible IP to your instance. Click the *Associate* button in the
   dialog to link the public IP to your instance.

   .. figure:: associate_ip.png
      :alt: The Manage Floating IP Associations dialog
      :figclass: screenshot

      Here you can assign a floating IP address

#. If you didn't already have a Floating IP available, you may allocate one to
   your project by clicking on the *Allocate IP to Project* button along the top
   row in the Floating IP dashboard. A new dialog will open for allocating the
   floating IP.

   .. figure:: associate_pool.png
      :alt: The Allocate Floating IP dialog
      :figclass: screenshot

      This dialog allows you to allocate an IP address from Chameleon's public
      IP pool

   Click the *Allocate IP* button. The Floating IP dashboard will reload and you
   should see your new Floating IP appear in the list. You can now go back to
   step 2.

Step 2: connect via SSH
~~~~~~~~~~~~~~~~~~~~~~~~

Once your instance is running and has a floating IP associated, open a terminal
and connect using the private key you added during the launch step. All
Chameleon instances use ``cc`` as the default login username.

.. note::
   The instructions below assume macOS or Linux. Windows users can follow our
   `YouTube video on logging in via SSH on Windows <https://youtu.be/MDK5D2ptJiQ>`_.

.. code-block:: bash

   ssh -i /path/to/your/private/key cc@<your-floating-ip>

Replace ``/path/to/your/private/key`` with the path to your private key file
and ``<your-floating-ip>`` with the floating IP you associated in the previous
step.

.. tip::
   **New to SSH keys?** See this `SSH key guide
   <https://teaching-on-testbeds.github.io/hello-chameleon/#exercise-create-ssh-keys>`_
   for a walkthrough on generating and using key pairs.

Once connected, your terminal prompt changes to show the instance hostname,
confirming you are now running commands directly on the bare metal node:

.. code-block:: bash

   cc@my-first-instance:~$ lscpu
   Architecture:        x86_64
   CPU(s):              96
   Model name:          Intel(R) Xeon(R) Gold 6240R CPU @ 2.40GHz
   Thread(s) per core:  2
   Core(s) per socket:  24
   Socket(s):           2

Congratulations! You just created your first Chameleon instance!

What's next?
-------------

Now that you've reserved a node, launched an instance, and connected via SSH,
you're ready to start running experiments on Chameleon.

- **Go programmatic**: Our :doc:`JupyterHub and python-chi guide
  <jupyter-python-chi>` walks through the same workflow using Chameleon's
  Python library inside a Jupyter Notebook — no GUI required. Prefer the
  command line? See the :doc:`CLI guide <../technical/cli/index>` for
  scripting and automation via the OpenStack client.
- **Explore more hardware**: Browse `Resource Discovery`_, including virtual
  machine flavors and the reservation cart for reserving several resources at
  once, and read the :doc:`reservations guide
  <../technical/reservations/index>` to learn about advanced reservation
  options.
- **Browse experiment templates**: Check out `tutorials on Trovi
  <https://trovi.chameleoncloud.org/dashboard/artifacts?tags=experiment+pattern>`_
  for ready-made experiment patterns you can launch and adapt.
- **Watch and learn**: Visit our `webinar page
  <https://chameleoncloud.org/learn/webinars/>`_ for live tutorials and
  recorded walkthroughs.

If you have questions, :ref:`see our documentation on getting help <help>`.
For feedback on this guide, reach out via the |Help Desk|.
