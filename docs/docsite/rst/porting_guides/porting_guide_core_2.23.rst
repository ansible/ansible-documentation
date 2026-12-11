
.. _porting_2.23_guide_core:

*******************************
Ansible-core 2.23 Porting Guide
*******************************

This section discusses the behavioral changes between ``ansible-core`` 2.22 and ``ansible-core`` 2.23.

It is intended to assist in updating your playbooks, plugins,
and other parts of your Ansible infrastructure so they will work with this version of Ansible.

Review this page and the
`ansible-core Changelog for 2.23 <https://github.com/ansible/ansible/blob/stable-2.23/changelogs/CHANGELOG-v2.23.rst>`_
to understand necessary changes.

This document is part of a collection on porting.
The complete list of porting guides can be found at :ref:`porting guides <porting_guides>`.

.. contents:: Topics

.. _2.23_introduction:

Introduction
============

No notable changes

.. _2.23_playbook:

Playbook
========

No notable changes

.. _2.23_engine:

Engine
======

No notable changes

.. _2.23_plugin_api:

Plugin API
==========

.. _2.23_command_line:

Command Line
============

* ``ansible-playbook --start-at-task`` now exits with a non-zero return code
  when no task matches the given name. Previously it printed
  ``[ERROR]: No matching task "<name>" found.`` but still exited with return
  code 0, so scripts and CI pipelines could mistake a run that executed no
  tasks for a successful one. If you relied on the old exit code, check the
  task name passed to ``--start-at-task``, or handle the non-zero exit code
  explicitly in your script.

.. _2.23_deprecated:

Deprecated
==========

No notable changes

.. _2.23_modules:

Modules
=======

Modules removed
---------------

The following modules no longer exist:

* No notable changes

Deprecation notices
-------------------

No notable changes

Noteworthy module changes
-------------------------

No notable changes

Plugins
=======

Noteworthy plugin changes
-------------------------

No notable changes

Porting custom scripts
======================

No notable changes

Networking
==========

No notable changes
