# QGIS Enhancement: Flexible History/Log Register

**Date** 2018/08/10

**Author** Nyall Dawson (@nyalldawson)

**Contact** nyall dot dawson at gmail dot com

**maintainer** @nyalldawson

**Version** QGIS 3.4

# Summary

Currently within QGIS, the Processing plugin records a log of any algorithms run by users and the parameters used for this algorithm. The history dialog gives a list of these algorithms, with the option to copy the algorithm run as a python string or re-run the algorithm using the same parameters:

![image](https://user-images.githubusercontent.com/1829991/43941431-79f3e62c-9cb7-11e8-962f-1a30cc6ff8b0.png)

Additionally, Processing adds a separate "Results Viewer" dock, which shows a temporary (lost on QGIS close) list of HTML outputs from algorithms:

![image](https://user-images.githubusercontent.com/1829991/43941528-db2b42d2-9cb7-11e8-8725-6d64f5526aea.png)

These features are used by Processing only, yet there is a strong demand for a universal "history" log, allowing other areas of QGIS to record log entries and provide user actions relating to these. Additionally, there is a need to allow certain log entries to be stored inside and associated with a particular QGIS project, allowing these entries to persist across installs and work within multi-user scenarios.

This is a highly desirable feature, given the ongoing trend toward open, accountable data processes and the need for QGIS to allow audit trails for the lifetime of a particular project.

## Potential uses

- Replacing the existing Processing history handling, allowing the history of algorithms executed while a project is open to be stored within that project as well as locally. Additionally, the full log contents of the algorithm can be stored for future reference.
- Recording exports from print layouts and atlases, and their location. Stored locally and within projects, with actions to open the outputs directly and open the target folder
- **Potentially: A project layer log, which stores interactions such as layer creation, layer removal, and layer edits inside a project's history only (not locally)**

## Proposed Solution

A new abstract class QgsAbstractHistoryProvider

QgsAbstractHistoryProvider subclasses would be created by each individual area of QGIS which wants to record entries in the history log.

/**
 * Returns the provider's unique key, which is used to associate existing history entries with the provider. 
 */
virtual QString key() const = 0;






QgsHistoryProviderRegistry

- addProvider( QgsAbstractHistoryProvider* provider SIP_TRANSFER )


Entries would be added to the log by calling a `addEntry` in QgsHistroyProviderRegistry. Adding an entry requires both the provider key, and a QVariant representing the provider-specific content for that entry. The entry content is deliberately kept free-form, to allow individual providers the flexibility to store any required content without restriction. (It is anticipated that most entries will consist of QVariantMaps.)

- addEntry( const QString& providerKey, const QVariant& entry, const HistoryEntryOptions& options );

The HistoryEntryOptions is a simple struct, used to control how the entry will be handled. Initially the options will be:

struct HistoryEntryOptions
{
  //! Whether the entry should be stored within the local history database
  bool storeLocally;

  //! Whether the entry should be stored inside the current project's history
  bool storeInProject;
};

When an entry is added to the registry, it is recorded to the corresponding databases alongside the current timestamp, the QGIS version, the logged on user name and account name, and the entry's variant (stored as XML, using QgsXmlUtils to convert the variant to XML). 









### Example(s)

(optional)

### Affected Files

(required if applicable)

## Performance Implications

**(required if known at design time)**

## Further Considerations/Improvements

*(optional)*

## Backwards Compatibility

**(required)**

## Issue Tracking ID(s)

*(optional)*

## Votes

(required)
