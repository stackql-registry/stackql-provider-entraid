--- 
title: entitlement_management_access_packages_assignment_policies_questions
hide_title: false
hide_table_of_contents: false
keywords:
  - entitlement_management_access_packages_assignment_policies_questions
  - identity_governance
  - entra_id
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the entitlement_management_access_packages_assignment_policies_questions resource in the entra_id identity_governance service using SQL"
custom_edit_url: null
image: /img/stackql-entra_id-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>entitlement_management_access_packages_assignment_policies_questions</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="entitlement_management_access_packages_assignment_policies_questions" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="entra_id.identity_governance.entitlement_management_access_packages_assignment_policies_questions" /></td></tr>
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
    <td><CopyableCode code="isAnswerEditable" /></td>
    <td><code>boolean</code></td>
    <td>Specifies whether the requestor is allowed to edit answers to questions for an assignment by posting an update to accessPackageAssignmentRequest.</td>
</tr>
<tr>
    <td><CopyableCode code="isRequired" /></td>
    <td><code>boolean</code></td>
    <td>Whether the requestor is required to supply an answer or not.</td>
</tr>
<tr>
    <td><CopyableCode code="localizations" /></td>
    <td><code>array</code></td>
    <td>The text of the question represented in a format for a specific locale.</td>
</tr>
<tr>
    <td><CopyableCode code="sequence" /></td>
    <td><code>number (int32)</code></td>
    <td>Relative position of this question when displaying a list of questions to the requestor.</td>
</tr>
<tr>
    <td><CopyableCode code="text" /></td>
    <td><code>string</code></td>
    <td>The text of the question to show to the requestor.</td>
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
    <td><CopyableCode code="isAnswerEditable" /></td>
    <td><code>boolean</code></td>
    <td>Specifies whether the requestor is allowed to edit answers to questions for an assignment by posting an update to accessPackageAssignmentRequest.</td>
</tr>
<tr>
    <td><CopyableCode code="isRequired" /></td>
    <td><code>boolean</code></td>
    <td>Whether the requestor is required to supply an answer or not.</td>
</tr>
<tr>
    <td><CopyableCode code="localizations" /></td>
    <td><code>array</code></td>
    <td>The text of the question represented in a format for a specific locale.</td>
</tr>
<tr>
    <td><CopyableCode code="sequence" /></td>
    <td><code>number (int32)</code></td>
    <td>Relative position of this question when displaying a list of questions to the requestor.</td>
</tr>
<tr>
    <td><CopyableCode code="text" /></td>
    <td><code>string</code></td>
    <td>The text of the question to show to the requestor.</td>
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
    <td><a href="#parameter-access_package_id"><code>access_package_id</code></a>, <a href="#parameter-access_package_assignment_policy_id"><code>access_package_assignment_policy_id</code></a>, <a href="#parameter-access_package_question_id"><code>access_package_question_id</code></a></td>
    <td></td>
    <td>Questions that are posed to the  requestor.</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-access_package_id"><code>access_package_id</code></a>, <a href="#parameter-access_package_assignment_policy_id"><code>access_package_assignment_policy_id</code></a></td>
    <td></td>
    <td>Questions that are posed to the  requestor.</td>
</tr>
<tr>
    <td><a href="#insert"><CopyableCode code="insert" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-access_package_id"><code>access_package_id</code></a>, <a href="#parameter-access_package_assignment_policy_id"><code>access_package_assignment_policy_id</code></a></td>
    <td></td>
    <td></td>
</tr>
<tr>
    <td><a href="#update"><CopyableCode code="update" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-access_package_id"><code>access_package_id</code></a>, <a href="#parameter-access_package_assignment_policy_id"><code>access_package_assignment_policy_id</code></a>, <a href="#parameter-access_package_question_id"><code>access_package_question_id</code></a></td>
    <td></td>
    <td></td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-access_package_id"><code>access_package_id</code></a>, <a href="#parameter-access_package_assignment_policy_id"><code>access_package_assignment_policy_id</code></a>, <a href="#parameter-access_package_question_id"><code>access_package_question_id</code></a></td>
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
<tr id="parameter-access_package_assignment_policy_id">
    <td><CopyableCode code="access_package_assignment_policy_id" /></td>
    <td><code>string</code></td>
    <td>The unique identifier of accessPackageAssignmentPolicy</td>
</tr>
<tr id="parameter-access_package_id">
    <td><CopyableCode code="access_package_id" /></td>
    <td><code>string</code></td>
    <td>The unique identifier of accessPackage</td>
</tr>
<tr id="parameter-access_package_question_id">
    <td><CopyableCode code="access_package_question_id" /></td>
    <td><code>string</code></td>
    <td>The unique identifier of accessPackageQuestion</td>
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

Questions that are posed to the  requestor.

```sql
SELECT
id,
isAnswerEditable,
isRequired,
localizations,
sequence,
text
FROM entra_id.identity_governance.entitlement_management_access_packages_assignment_policies_questions
WHERE access_package_id = '{{ access_package_id }}' -- required
AND access_package_assignment_policy_id = '{{ access_package_assignment_policy_id }}' -- required
AND access_package_question_id = '{{ access_package_question_id }}' -- required
;
```
</TabItem>
<TabItem value="list">

Questions that are posed to the  requestor.

```sql
SELECT
id,
isAnswerEditable,
isRequired,
localizations,
sequence,
text
FROM entra_id.identity_governance.entitlement_management_access_packages_assignment_policies_questions
WHERE access_package_id = '{{ access_package_id }}' -- required
AND access_package_assignment_policy_id = '{{ access_package_assignment_policy_id }}' -- required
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
INSERT INTO entra_id.identity_governance.entitlement_management_access_packages_assignment_policies_questions (
id,
isAnswerEditable,
isRequired,
localizations,
sequence,
text,
access_package_id,
access_package_assignment_policy_id
)
SELECT 
'{{ id }}',
{{ isAnswerEditable }},
{{ isRequired }},
'{{ localizations }}',
{{ sequence }},
'{{ text }}',
'{{ access_package_id }}',
'{{ access_package_assignment_policy_id }}'
RETURNING
id,
isAnswerEditable,
isRequired,
localizations,
sequence,
text
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: entitlement_management_access_packages_assignment_policies_questions
  props:
    - name: access_package_id
      value: "{{ access_package_id }}"
      description: Required parameter for the entitlement_management_access_packages_assignment_policies_questions resource.
    - name: access_package_assignment_policy_id
      value: "{{ access_package_assignment_policy_id }}"
      description: Required parameter for the entitlement_management_access_packages_assignment_policies_questions resource.
    - name: id
      value: "{{ id }}"
      description: |
        The unique identifier for an entity. Read-only.
    - name: isAnswerEditable
      value: {{ isAnswerEditable }}
      description: |
        Specifies whether the requestor is allowed to edit answers to questions for an assignment by posting an update to accessPackageAssignmentRequest.
    - name: isRequired
      value: {{ isRequired }}
      description: |
        Whether the requestor is required to supply an answer or not.
    - name: localizations
      description: |
        The text of the question represented in a format for a specific locale.
      value:
        - languageCode: "{{ languageCode }}"
          text: "{{ text }}"
    - name: sequence
      value: {{ sequence }}
      description: |
        Relative position of this question when displaying a list of questions to the requestor.
    - name: text
      value: "{{ text }}"
      description: |
        The text of the question to show to the requestor.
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

No description available.

```sql
UPDATE entra_id.identity_governance.entitlement_management_access_packages_assignment_policies_questions
SET 
id = '{{ id }}',
isAnswerEditable = {{ isAnswerEditable }},
isRequired = {{ isRequired }},
localizations = '{{ localizations }}',
sequence = {{ sequence }},
text = '{{ text }}'
WHERE 
access_package_id = '{{ access_package_id }}' --required
AND access_package_assignment_policy_id = '{{ access_package_assignment_policy_id }}' --required
AND access_package_question_id = '{{ access_package_question_id }}' --required
RETURNING
id,
isAnswerEditable,
isRequired,
localizations,
sequence,
text;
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
DELETE FROM entra_id.identity_governance.entitlement_management_access_packages_assignment_policies_questions
WHERE access_package_id = '{{ access_package_id }}' --required
AND access_package_assignment_policy_id = '{{ access_package_assignment_policy_id }}' --required
AND access_package_question_id = '{{ access_package_question_id }}' --required
AND If-Match = '{{ If-Match }}'
;
```
</TabItem>
</Tabs>
