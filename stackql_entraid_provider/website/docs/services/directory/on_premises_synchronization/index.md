--- 
title: on_premises_synchronization
hide_title: false
hide_table_of_contents: false
keywords:
  - on_premises_synchronization
  - directory
  - entra_id
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the on_premises_synchronization resource in the entra_id directory service using SQL"
custom_edit_url: null
image: /img/stackql-entra_id-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>on_premises_synchronization</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="on_premises_synchronization" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="entra_id.directory.on_premises_synchronization" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' },
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="get">

Retrieved navigation property

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><CopyableCode code="id" /></td>
    <td><code>string</code></td>
    <td>The unique identifier for an entity. Read-only.</td>
</tr>
<tr>
    <td><CopyableCode code="configuration" /></td>
    <td><code></code></td>
    <td>Consists of configurations that can be fine-tuned and impact the on-premises directory synchronization process for a tenant. Nullable.</td>
</tr>
<tr>
    <td><CopyableCode code="features" /></td>
    <td><code>object</code></td>
    <td> (title: onPremisesDirectorySynchronizationFeature)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

Retrieved collection

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><CopyableCode code="id" /></td>
    <td><code>string</code></td>
    <td>The unique identifier for an entity. Read-only.</td>
</tr>
<tr>
    <td><CopyableCode code="configuration" /></td>
    <td><code></code></td>
    <td>Consists of configurations that can be fine-tuned and impact the on-premises directory synchronization process for a tenant. Nullable.</td>
</tr>
<tr>
    <td><CopyableCode code="features" /></td>
    <td><code>object</code></td>
    <td> (title: onPremisesDirectorySynchronizationFeature)</td>
</tr>
</tbody>
</table>
</TabItem>
</Tabs>

## Methods

The following methods are available for this resource:

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Accessible by</th>
    <th>Required Params</th>
    <th>Optional Params</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><a href="#get"><CopyableCode code="get" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-on_premises_directory_synchronization_id"><code>on_premises_directory_synchronization_id</code></a></td>
    <td></td>
    <td>Read the properties and relationships of an onPremisesDirectorySynchronization object.</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>Read the properties and relationships of an onPremisesDirectorySynchronization object.</td>
</tr>
<tr>
    <td><a href="#insert"><CopyableCode code="insert" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td></td>
    <td></td>
    <td></td>
</tr>
<tr>
    <td><a href="#update"><CopyableCode code="update" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-on_premises_directory_synchronization_id"><code>on_premises_directory_synchronization_id</code></a></td>
    <td></td>
    <td>Update the properties of an onPremisesDirectorySynchronization object.</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-on_premises_directory_synchronization_id"><code>on_premises_directory_synchronization_id</code></a></td>
    <td><a href="#parameter-If-Match"><code>If-Match</code></a></td>
    <td></td>
</tr>
</tbody>
</table>

## Parameters

Parameters can be passed in the `WHERE` clause of a query. Check the [Methods](#methods) section to see which parameters are required or optional for each operation.

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr id="parameter-on_premises_directory_synchronization_id">
    <td><CopyableCode code="on_premises_directory_synchronization_id" /></td>
    <td><code>string</code></td>
    <td>The unique identifier of onPremisesDirectorySynchronization</td>
</tr>
<tr id="parameter-If-Match">
    <td><CopyableCode code="If-Match" /></td>
    <td><code>string</code></td>
    <td>ETag</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' },
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="get">

Read the properties and relationships of an onPremisesDirectorySynchronization object.

```sql
SELECT
id,
configuration,
features
FROM entra_id.directory.on_premises_synchronization
WHERE on_premises_directory_synchronization_id = '{{ on_premises_directory_synchronization_id }}' -- required
;
```
</TabItem>
<TabItem value="list">

Read the properties and relationships of an onPremisesDirectorySynchronization object.

```sql
SELECT
id,
configuration,
features
FROM entra_id.directory.on_premises_synchronization
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="insert"
    values={[
        { label: 'insert', value: 'insert' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="insert">

No description available.

```sql
INSERT INTO entra_id.directory.on_premises_synchronization (
id,
configuration,
features
)
SELECT 
'{{ id }}',
'{{ configuration }}',
'{{ features }}'
RETURNING
id,
configuration,
features
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: on_premises_synchronization
  props:
    - name: id
      value: "{{ id }}"
      description: |
        The unique identifier for an entity. Read-only.
    - name: configuration
      value: "{{ configuration }}"
      description: |
        Consists of configurations that can be fine-tuned and impact the on-premises directory synchronization process for a tenant. Nullable.
    - name: features
      value:
        allowOnPremUpdateOfOnPremisesObjectIdentifierEnabled: {{ allowOnPremUpdateOfOnPremisesObjectIdentifierEnabled }}
        blockCloudObjectTakeoverThroughHardMatchEnabled: {{ blockCloudObjectTakeoverThroughHardMatchEnabled }}
        blockSoftMatchEnabled: {{ blockSoftMatchEnabled }}
        bypassDirSyncOverridesEnabled: {{ bypassDirSyncOverridesEnabled }}
        cloudPasswordPolicyForPasswordSyncedUsersEnabled: {{ cloudPasswordPolicyForPasswordSyncedUsersEnabled }}
        concurrentCredentialUpdateEnabled: {{ concurrentCredentialUpdateEnabled }}
        concurrentOrgIdProvisioningEnabled: {{ concurrentOrgIdProvisioningEnabled }}
        deviceWritebackEnabled: {{ deviceWritebackEnabled }}
        directoryExtensionsEnabled: {{ directoryExtensionsEnabled }}
        fopeConflictResolutionEnabled: {{ fopeConflictResolutionEnabled }}
        groupWriteBackEnabled: {{ groupWriteBackEnabled }}
        passwordSyncEnabled: {{ passwordSyncEnabled }}
        passwordWritebackEnabled: {{ passwordWritebackEnabled }}
        quarantineUponProxyAddressesConflictEnabled: {{ quarantineUponProxyAddressesConflictEnabled }}
        quarantineUponUpnConflictEnabled: {{ quarantineUponUpnConflictEnabled }}
        softMatchOnUpnEnabled: {{ softMatchOnUpnEnabled }}
        synchronizeUpnForManagedUsersEnabled: {{ synchronizeUpnForManagedUsersEnabled }}
        unifiedGroupWritebackEnabled: {{ unifiedGroupWritebackEnabled }}
        userForcePasswordChangeOnLogonEnabled: {{ userForcePasswordChangeOnLogonEnabled }}
        userWritebackEnabled: {{ userWritebackEnabled }}
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update"
    values={[
        { label: 'update', value: 'update' }
    ]}
>
<TabItem value="update">

Update the properties of an onPremisesDirectorySynchronization object.

```sql
UPDATE entra_id.directory.on_premises_synchronization
SET 
id = '{{ id }}',
configuration = '{{ configuration }}',
features = '{{ features }}'
WHERE 
on_premises_directory_synchronization_id = '{{ on_premises_directory_synchronization_id }}' --required
RETURNING
id,
configuration,
features;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete"
    values={[
        { label: 'delete', value: 'delete' }
    ]}
>
<TabItem value="delete">

No description available.

```sql
DELETE FROM entra_id.directory.on_premises_synchronization
WHERE on_premises_directory_synchronization_id = '{{ on_premises_directory_synchronization_id }}' --required
AND If-Match = '{{ If-Match }}'
;
```
</TabItem>
</Tabs>
