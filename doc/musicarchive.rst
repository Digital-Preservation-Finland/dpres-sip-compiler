Additional Info for Handling the Data of Music Archive Finland
==============================================================

Here are additional details about the configuration and content preparations
for the data of Music Archive Finland.

Configuration
-------------

For the data of Music Archive Finland, the configuration template is located
at ``dpres_sip_compiler/conf/config_musicarchive_template.conf``
Copy the file to ``~/.config/dpres-sip-compiler/config.conf``
(or to some other path of your choice) and modify organization name,
contract ID and SIP signing key to it.

Content Preparation
-------------------

For the data of Music Archive Finland, the descriptive metadata of a package
needs to be in the source path root named as ``*___metadata.xml`` (where
``*`` is any string). There may be several descriptive metadata files. The
structured administrative metadata must be given as as single
``*___metadata.csv`` file, which needs to be in the source path root. The
CSV structure has been agreed in advance. These files are utilized in
packaging, but these will not be included in the package as separate digital
objects.

For normalization, migration and conversion events, the file pair
information of every CSV row linked to the event is appended to the
``eventOutcomeDetail`` of the PREMIS event, one line per file, e.g.::

    File pair ID: 1, role: outcome, filename: file001.xml
    File pair ID: 1, role: source, filename: file001.musicxml

The values are read from the CSV columns ``poo-sip-obj-y-nro``,
``poo-sip-obj-x-rooli-selite`` and ``objekti-nimi``. Missing columns or
``null`` values are skipped.

Skipped Content
---------------

Metadata XML and CSV files described in the previous chapter, hidden files,
and hidden directories will not be included as separate digital objects in the
package during compilation. These files are also silently skipped during
validation without producing any notes in the validation results.
