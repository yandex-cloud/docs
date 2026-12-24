---
title: How to manage dashboard elements in {{ monitoring-full-name }}
description: In this guide, you will learn how to manage dashboard elements in {{ monitoring-name }}.
alternate:
  - href: en/monium/operations/dashboard/widget-management.md
    type: text/markdown
    title: Markdown version
---

# Managing widgets

You can manage widgets on the dashboard: duplicate, copy to another dashboard, share a link to a widget, etc. Available actions are widget type-specific.

## Chart {#graph}

1. On the home page, select **Dashboards** and open a dashboard or [create a new one](../dashboard/create.md). 
1. [Add](../dashboard/add-widget.md#graph) and configure a chart. 
1. Click ![image](../../../_assets/console-icons/ellipsis.svg) in the top-right corner of your widget. 
1. In the menu that opens, select one of these options:

    * **Edit**: Edit query, chart type, or other parameters.
    * **Duplicate**: Create a copy of the widget on the current dashboard.
    * **Copy to another dashboard**: Create a copy of the widget on a selected dashboard.
    * **Add to selection**: Add the widget to a selection. With several widgets selected, you can copy them to the clipboard and paste onto a dashboard.
    * **Share**: Share the chart using one of the following options:
      
      * **Publication**: Link to the dashboard in {{ monitoring-name }}.
      * **Export**: Save as `CSV` or `JSON`.
    
    * **Share screenshot**:
      
      * **Copy screenshot**: Save a screenshot of the chart to the clipboard in `PNG` format.
      * **Copy link to screenshot**: Save a screenshot of the chart in `PNG` format to the {{ monitoring-name }} storage and copy a link to that screenshot to the clipboard.
    
    * **Fixed time range**: Set a fixed time scale for the chart: `1 hour`, `1 day`, `1 week`, or `1 month`.
    * **Show legend**: Display the chart legend.
    * **Create alert**: Create an alert for the chart query.
    * **Delete**: Delete the widget.

## Alert {#alert}

1. Open a dashboard or [create a new one](../dashboard/create.md). 
1. [Add](../dashboard/add-widget.md#alert) and configure an alert.
1. Click ![image](../../../_assets/console-icons/ellipsis.svg) in the top-right corner of your widget. 
1. In the menu that opens, select one of these options:

    * **Edit**: Open the alert editing menu.
    * **Duplicate**: Create a copy of the widget on the current dashboard.
    * **Copy to another dashboard**: Create a copy of the widget on a selected dashboard.
    * **Add to selection**: Add the widget to the list of selected ones.
    * **Share screenshot**:
      
      * **Copy screenshot**: Save a screenshot of the widget in `PNG` format to the clipboard.
      * **Copy link to screenshot**: Save a screenshot of the widget in `PNG` format to the {{ monitoring-name }} storage and copy a link to that screenshot to the clipboard.
    
    * **Delete**: Delete the widget.
