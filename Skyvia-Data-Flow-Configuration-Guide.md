# Skyvia Data Flow Configuration Guide

## Document Information

| **Attribute** | **Details** |
| ----- | ----- |
| **Created Date** | October 12, 2026 |
| **Author** | Oleksandra Zhupynska |
| **Status** | Active |
| **Category** | Integration Guide |

## Revision History

| Version | Date | Description | Author |
| ----- | ----- | ----- | ----- |
|  |  |  |  |

## Overview

This guide describes how to configure a Skyvia Data Flow to:

* filter customer records by region,
* transform address details by creating a **FullAddress** field that combines the **Address**, **City**, and **Country** fields,
* configure a result expression to track the number of successfully processed rows,
* insert the processed records into a target database table.

### Workflow Steps

1. [Configure source](#1-configure-source)
2. [Add transformation (Extend)](#2-add-transformation-extend)
3. [Configure variables and result expression](#3-configure-variables-and-result-expression)
4. [Add row count component](#4-add-row-count-component)
5. [Configure target](#5-configure-target)
6. [Execute and verify](#6-execute-and-verify)

## 1 Configure Source

To configure the data source:

1. Open the Skyvia Data Flow editor by selecting **Create New** > **Data Flow**.
2. In the left pane, drag the **Source** component onto the diagram canvas.
3. Select the **Source** component. The editing pane opens.
4. In the editing pane, under **Connection**, select **Source Demo DB**. Under **Actions**, select **Execute Query**.
5. In the **Query Model** section, select **Open in Editor**. The query editor opens.
6. In the list of tables on the left, select **Customers** to view its fields.
7. Drag **CompanyName**, **Address**, **City**, and **Country** to the **Result Fields** section.
8. Drag **Country** to the **Filters** section.
9. In the editing pane that opens, select the **List** tab. Set the filter mode to **is in list**, and select Germany and Sweden from the list. The selected countries appear in the **Filters** field.
10. Apply the changes.

The data source is configured.

*Useful link*: [Source](https://docs.skyvia.com/data-integration/data-flow/components/source.html)

## 2 Add Transformation (Extend)

To transform address details and create the **FullAddress** field:

1. Drag the **Extend** component onto the diagram canvas and connect it to the **Source** component.
2. Select the **Extend** component to open its settings.
3. In the editing pane, open **Output Schema** in edit mode.
4. Add a new column named **FullAddress**.
5. In the **Value** field, enter the following expression to construct the full address:

```text
Address + ', ' + City + ', ' + Country
```

6. Apply changes.

The **FullAddress** field is configured.

*Useful link*: [Extend](https://docs.skyvia.com/data-integration/data-flow/components/extend.html)

## 3 Configure Variables and Result Expression

To retrieve detailed results after the data flow runs, configure a variable and a result expression as follows:

1. On the toolbar in the upper-left corner, select **Variables** and create a variable with the following parameters:

   * **Name**: `Success`
   * **Type**: `Integer`
   * **Default value**: `0`
   * **Null**: Unchecked
2. On the toolbar in the upper-left corner, select **Result** to open the **Expression Editor**.
3. Set the **Success Rows** expression to:

```text
@Success
```

The result expression is configured.

*Useful link*: [Parameters and variables](https://docs.skyvia.com/data-integration/data-flow/parameters-and-variables.html)

## 4 Add Row Count Component

To determine the number of success rows, configure the **Row Count** component as follows:

1. Drag the **Row Count** component onto the canvas.
2. Connect the output of **Extend** to the input of **Row Count** using the blue circle for regular outputs (use the red circle for error outputs).
3. Select **Row Count** and set the **Variable** property to `@Success`.

The **Row Count** component is configured.

*Useful link*: [Results](https://docs.skyvia.com/data-integration/data-flow/results.html)

## 5 Configure Target

To configure the target database table:

1. Drag the **Target** component onto the diagram canvas and connect it to the output of the **Row Count** component.
2. Select the **Target** component to open its settings.
3. In the editing pane, configure the following settings:

   * **Connection**: `Target Demo DB`
   * **Action**: `Insert`
   * **Table**: `Contact`
4. Open the **Parameters** field in edit mode. The **Mapping Editor** opens.
5. In the **Mapping Editor**, map the following fields:
   * `Company` → `CompanyName`
   * `ShippingAddress` → `FullAddress`
   * `ShippingCity` → `City`
   * `ShippingCountry` → `Country`
6. Apply the changes.

The target database is configured.

*Useful link*: [Target](https://docs.skyvia.com/data-integration/data-flow/components/target.html)

## 6 Execute and Verify

Execute the data flow as follows:

1. Select **Save** in the top-left menu.
2. Switch to **Debug Mode**.
3. Select **Execute**.
4. Once the data flow has run, select the icon next to the execution status to view the execution details.
5. Verify that **Execution status** displays **Succeeded** and **Success Rows** displays the number of successfully processed rows.

*Useful link*: [Integration run history](https://docs.skyvia.com/data-integration/integration-run-history.html#replication)