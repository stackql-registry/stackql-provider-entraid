--- 
title: synchronization_templates_schema_filter_operators
hide_title: false
hide_table_of_contents: false
keywords:
  - synchronization_templates_schema_filter_operators
  - applications
  - entra_id
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the synchronization_templates_schema_filter_operators resource in the entra_id applications service using SQL"
custom_edit_url: null
image: /img/stackql-entra_id-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>synchronization_templates_schema_filter_operators</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="synchronization_templates_schema_filter_operators" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="entra_id.applications.synchronization_templates_schema_filter_operators" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' }
    ]}
>
<TabItem value="get">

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
    <td><CopyableCode code="arity" /></td>
    <td><code>string</code></td>
    <td> (Binary, Unary) (title: scopeOperatorType)</td>
</tr>
<tr>
    <td><CopyableCode code="multivaluedComparisonType" /></td>
    <td><code>string</code></td>
    <td> (All, Any) (title: scopeOperatorMultiValuedComparisonType)</td>
</tr>
<tr>
    <td><CopyableCode code="supportedAttributeTypes" /></td>
    <td><code>array</code></td>
    <td>Attribute types supported by the operator. The possible values are: Boolean, Binary, Reference, Integer, String.</td>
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
    <td><a href="#parameter-application_id"><code>application_id</code></a>, <a href="#parameter-synchronization_template_id"><code>synchronization_template_id</code></a></td>
    <td></td>
    <td>List all operators supported in the scoping filters.</td>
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
<tr id="parameter-application_id">
    <td><CopyableCode code="application_id" /></td>
    <td><code>string</code></td>
    <td>The unique identifier of application</td>
</tr>
<tr id="parameter-synchronization_template_id">
    <td><CopyableCode code="synchronization_template_id" /></td>
    <td><code>string</code></td>
    <td>The unique identifier of synchronizationTemplate</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' }
    ]}
>
<TabItem value="get">

List all operators supported in the scoping filters.

```sql
SELECT
id,
arity,
multivaluedComparisonType,
supportedAttributeTypes
FROM entra_id.applications.synchronization_templates_schema_filter_operators
WHERE application_id = '{{ application_id }}' -- required
AND synchronization_template_id = '{{ synchronization_template_id }}' -- required
;
```
</TabItem>
</Tabs>
