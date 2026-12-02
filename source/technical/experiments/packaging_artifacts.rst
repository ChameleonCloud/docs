.. _trovi-packaging:

Packaging shared artifacts
==========================

You can contribute artifacts to Trovi in a variety of ways. First, consider the
type of contribution you would like to make.

I have an existing experiment, and want to share it
---------------------------------------------------

If you have already run your experiment on Chameleon, see :ref:`trovi-upload`
below.

I want to contribute to an existing artifact
--------------------------------------------

If there is an existing Trovi artifact on GitHub, and you would like to
contribute to it, we recommend following the typical GitHub workflow for
contributing to a repository.

* Fork the repository/artifact - When you fork a repository, you are making
  your own personal copy of the files.
* Make your changes - In your fork, edit the experiment files as needed.
* Submit a pull request - On GitHub, you can open a pull request to contribute
  your changes

Instead of contributing to the original artifact, you can also upload your new
GitHub repository as your own artifact, by following the steps for
:ref:`trovi-upload`. Make sure to credit the original author if this is the
case.

I want to start a new experiment
--------------------------------

To start a new experiment on Chameleon, we first recommend finding one that is
similar to yours. If there isn't one that matches, try to find one that has a
similar experimental topology. Similar to contributing to an existing artifact,
fork this experiment and make edits. You can combine snippets and code from
multiple artifacts if needed.

To test your experiment, see our documentation for :ref:`testbed interfaces
<gui>`. Or, you can upload your experiment as a private artifact, and iterate
through Trovi.

.. _trovi-upload:

Uploading to Trovi
------------------

To upload a Trovi artifact, select "Create" in the nav bar.

For now, we will assume you haven't configured a ``trovi.json`` file with the
metadata details of your experiment.

First, we'll set up the content of your experiment if you already have it
public on GitHub. If not, continue to the next step and you can add content
later. Start with entering the GitHub repository URL in the first field under
step 1. Here, you can pin your content to a git branch or tag, or use the
default "HEAD", which will pick the current latest commit.

Next, select how the artifact is run under "How users launch it."

* By default, when someone launches your artifact, it will be loaded into a
  small JupyterLab server, which lets you orchestrate resources.
* Alternatively, you can swap the launch option to "Chameleon bare metal,"
  which will instead load your artifact content into a freshly provisioned bare
  metal node. Users can access this over SSH. You can provide default values for
  how this node should be set up by specifying the site, node type, and OS
  image. You can configure multiple launch options if your artifact works with
  multiple configurations.

Next, specify the metadata details for your experiment. The title and short
description will appear in the artifact list, while the long description will
be displayed when a user views your artifact details. Select tags that match
your experiment, and whether the artifact should be public or private. Enter
yourself as an artifact author. If your experiment is based on someone else's
artifact, you can credit them in the author field as well.

Once you click "Create artifact" you'll be redirected to the detail page for
the newly created artifact. From here, you can edit any of the artifact details
from above.

Importing from ``trovi.json``
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

A ``trovi.json`` file is an RO-crate file that contains an artifact's metadata,
allowing Trovi to automatically import this data from GitHub, meaning the only
step required to create a trovi artifact is to paste your repository URL.

To create a ``trovi.json`` file, you can either use the `Trovi CLI
<https://github.com/chameleonCloud/troviclient>`_, or fill in the metadata using
the artifact create form as normal. Once you create your artifact, from the
edit page, you can export a ``trovi.json`` file. Add this file to the root
directory of your GitHub repository in order to register it. When creating
subsequent versions of your artifact, you can choose "Sync from GitHub" to
update metadata from this file.

.. _trovi-new-version:

Updating artifact content
-------------------------

From the artifact edit page, you can click the "New Version" button to update
your artifact's contents. From here, you can once again import from GitHub and
edit launch options. Alternatively you can instead create a version from a disk
image or heat template by selecting the corresponding tab.

.. _trovi-edit:

Editing artifacts
-----------------

You can edit an artifact's metadata, including its title, description, and list
of authors at any time. To delete single artifact
versions, click the "trashcan" icon next to it in the edit view. To delete the
entire artifact, click the red "Delete All" button.

.. note::
   Any artifacts published to :ref:`Zenodo <trovi-zenodo>` cannot be deleted.

.. figure:: sharing_edit_meta.gif
   :alt: Animation of editing an artifact's metadata.
   :figclass: screenshot

This edit view is also available from Trovi via the "Edit" button.

Editing related artifacts
^^^^^^^^^^^^^^^^^^^^^^^^^

From the artifact edit page on the Trovi dashboard, you can also add links to other related artifacts on Trovi. This can be useful if you have multiple artifacts that are part of a related project, or if you'd like to showcase a collection of artifacts on a broad topic, e.g., a series of assignments supporting a course on machine learning operations. All artifacts that you link to your artifact will appear under "Related Artifacts" after the artifact's description.

.. figure:: link_table.png
   :alt: Browsing the table of artifacts to link.
   :figclass: screenshot

While editing an artifact, under "Linked Artifacts", you will see a table of all artifacts. Search or scroll to find the artifact you wish to link, and click the checkbox next to it. Below this table, you can rearrange the order of linked artifacts by dragging and dropping them. Click "Save Links" to save your changes.

.. _trovi-videos-publications:

Adding videos and publications
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

From the artifact edit page on the Trovi dashboard, you can also add videos,
such as a recorded talk or demo, and publications that describe or use your
artifact. They appear after the artifact's description, in the order listed.

Under **Videos**, click **Add Video** and paste the video's URL. YouTube and
Vimeo videos will be embeded on the artifact's page automatically.

Under **Publications**, either click **Add Publication** fill in the form fields or add from BibTex.

If you import your artifact from GitHub, you can also list videos and
publications in the repository's ``trovi.json``, using the RO-Crate ``video``
and ``citation`` properties.

.. _trovi-sharing:

Adjusting sharing settings
--------------------------

When you first upload your packaged artifact to Trovi, its visibility is set as
private, meaning only you can see or launch it. There are multiple options to
change the visibility of the artifact, and you have the option to decide how
visible you want it to be.

1. **Publish with DOI**: this option allows you to :ref:`publish a version of your
   artifact to Zenodo <trovi-zenodo>` and receive a DOI, which you can use to
   cite your artifact in, e.g., an academic paper.
2. **Publish without DOI**: this option allows any Chameleon user to find and
   launch your artifact. It can be useful if you want to distribute the artifact
   widely but do not necessarily wish to publish it to Zenodo and get a DOI
   for citation.
3. **Share via private link**: this option allows you to share the experiment with
   select people, like individual colleagues, advisors, or students. Anybody in
   possession of the link can view and launch any version of the artifact.

To make your artifact public (options 1 or 2), open the artifact in Trovi, click
**Edit**, and change the **Visibility** dropdown from ``private`` to ``public``.
Publishing to Zenodo and receiving a DOI is a separate step described in
:ref:`trovi-zenodo`.

To share a private artifact via secret link (option 3), open the artifact in
Trovi, click **Edit**, and copy the **Shareable Secret Link** shown beneath the
Visibility field. Anyone with this link can view and launch the artifact without
needing explicit role assignment.

.. _trovi-roles:

Assigning roles to other users
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
.. figure:: sharing_edit_roles.png
   :alt: Screenshot of the artifact role menu
   :figclass: screenshot

You can assign roles to other users which allow them to collaborate on your artifacts.
There are two roles: **Collaborator** and **Administrator**.

**Collaborators** are allowed to edit artifact metadata, upload new versions,
delete old versions, and share private artifacts.

**Administrators** have full control over the artifact, including
assigning roles to other users.

Artifact owners cannot have their Adminstrator privileges removed.

.. _trovi-comment-moderation:

Moderating comments on your artifact
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Comments are published immediately, without prior review. The artifact's owner
and any user with the **Administrator** role can hide a comment after the fact
with the **Flag** button, and restore it with **Approve**. When flagging, you
may record a reason, which only the comment's author and the artifact's
administrators can see. Administrators can also delete any comment on their
artifact.

.. _trovi-zenodo:

Publishing to Zenodo
^^^^^^^^^^^^^^^^^^^^

.. attention::
   You can only request a DOI for artifacts uploaded via the Jupyter interface.
   You cannot request a DOI for an artifact version uploaded via git.

Trovi is intended for sharing work in progress with a limited group of "friends
and family". However, once you complete your experiment package you may want to
publish it so that you can reference it from your paper. To do that Chameleon
supports integration with Zenodo, an open-access storage repository backed by
CERN, for permanent artifact hosting. To share your artifact and store it on
Zenodo, go to the "Share" page for the artifact. On the right-hand side you'll
see a list of all versions you've saved. Pick the version you want to publish to
Zenodo and check "Request DOI", then click "Save."

.. important::

   Once published, **Zenodo artifacts cannot be deleted** and are additionally
   **publicly available**. Your artifact will appear in Trovi in the "Public"
   section, and any Chameleon user can access it, as can anybody on the
   Internet via Zenodo's own listing.

   If you wish to make your artifact public but don't to publish it, use the
   "Publish without DOI" option. With this option it is possible to make the
   artifact private later on if you wish; this is not possible when publishing
   to Zenodo.

   You can only request a DOI one time per artifact. If you want to update your
   experiment files and request a second DOI, you should instead create a new
   artifact.

This also creates a DOI, which you can easily include in your
paper. The artifacts shared on Zenodo also appear on Trovi.

.. tip::
   Publishing to Zenodo is one way to keep your work available long-term.
   For a full rundown of how long Chameleon resources and artifacts are
   retained by default, and other options for extending their lifespan, see
   the Tips and Tricks post `Extending Your Research Artifacts' Lifespan
   <https://blog.chameleoncloud.org/posts/extending-your-research-artifacts-lifespan/>`_.

Exporting via git
-----------------

If you wish to move your code and notebooks outside of your Jupyter notebook,
one option is to export it into a git repository.

#. Click the "+" button on the top left of your notebook, and choose "Terminal".

#. Run the command ``cd work``. If there is a specific directory you wish to
   export, you can ``cd`` again into it.

#. Follow the instructions to set up a repository per your git host. For GitHub
   see `this document <https://docs.github.com/en/get-started/importing-your-projects-to-github/importing-source-code-to-github/adding-locally-hosted-code-to-github>`_.

#. After the repository is set up, you should be able to commit and push with
   the git CLI.
