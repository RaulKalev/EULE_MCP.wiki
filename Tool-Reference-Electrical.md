# Electrical

The electrical surface contains 47 tools spanning circuit discovery, creation and editing, panel assignment, QA, reporting, route estimation, voltage-drop preparation, and fire-alarm workflows.

## Circuit lifecycle

| Tool | Description |
|---|---|
| `revit_get_electrical_circuits` | Lists electrical circuits (systems) in the active Revit document. Filter by panelName, circuitNumber, systemType (e.g. PowerCircuit). Options: includeElements (bool), includeParameters (bool), limit (int). |
| `revit_get_circuit_info` | Returns detailed information for one electrical circuit by element ID. |
| `revit_get_available_panels` | Lists electrical equipment elements (panels/distribution boards) that circuits can be assigned to. |
| `revit_get_available_cable_types` | Lists cable types in the project if available. Returns a warning if cable types are not separately defined — use revit_get_available_wire_types in that case. |
| `revit_get_available_wire_types` | Lists all wire types available in the active Revit document. |
| `revit_get_circuit_compatible_elements` | Finds elements and checks whether they can be added to an electrical circuit. Supports useSelection, elementIds, or category+filters query. Optionally validates against a targetCircuitId. |
| `revit_create_electrical_circuit` | Creates a new electrical circuit. Requires approval. Source: useSelection, elementIds, or category+filters. Optional: systemType (PowerCircuit/Data/FireAlarm/etc), panelElementId, panelName, wireTypeName. For a family with several electrical connectors (e.g. 2xRJ45), pass ONE element id plus connectorId to circuit a specific connector. |
| `revit_preview_assign_data_devices_to_patch_panels` | Read-only preview of bulk data-device → patch-panel circuit assignment: sorts data devices clockwise around the floor, applies per-type connector rules (default '1 x RJ45'=1, '2 x RJ45'=2), and plans one Data circuit per connector onto the given panels without exceeding each panel's 'Maximum Amount of Circuits'. Returns the full plan, per-panel utilization and validation report. Run before revit_assign_data_devices_to_patch_panels. |
| `revit_assign_data_devices_to_patch_panels` | Executes the data-device → patch-panel assignment previewed by revit_preview_assign_data_devices_to_patch_panels (pass the same arguments — the plan is rebuilt and re-validated; reruns never duplicate existing circuits). dryRun=true (default) only reports; atomic=true (default) rolls back everything on any failure. Requires approval in Revit. |
| `revit_add_elements_to_circuit` | Adds elements to an existing electrical circuit. Requires approval. Provide targetCircuitId and source: useSelection, elementIds, or category+filters. |
| `revit_reassign_circuit_panel` | Reassigns an electrical circuit to another panel. Requires approval. Provide circuitId and targetPanelElementId (preferred) or targetPanelName. |
| `revit_change_circuit_cable_or_wire_type` | Changes the cable/wire type of a circuit. Requires approval. Provide cableTypeName and/or wireTypeName. preferCableType=true tries cable type first and falls back to wire type if fallbackToWireType=true. |
| `revit_set_circuit_path_mode` | Sets the path mode of electrical circuits to 'All Devices'. Skips circuits with a user-defined custom path. Scope: useSelection=true (circuits containing selected elements), circuitIds (explicit list), or all circuits in the document when neither is provided. Requires approval. |
| `revit_set_circuit_parameter` | Sets a parameter value on one or more electrical circuits. Handles ALL storage types including ElementId (e.g. 'Cable Type' parameters that reference a wire/cable type element). 'value' accepts: a numeric element ID (as string) for ElementId params, or a literal string/number. Requires approval. Transaction-wrapped. Returns per-circuit success/failure detail. |
| `revit_find_uncircuited_elements` | Finds elements in electrical/lighting/data/fire/security categories that have no electrical circuit assignment. Checks via MEPModel.ElectricalSystems. Accepts: categories (string[], default all electrical), useSelection (bool), filters (JSON array), returnParameters (string[]), limit (int, default 1000). |
| `revit_check_circuit_health` | Central circuit QA tool. Configurable checks: MissingPanel, EmptyCircuitNumber, DuplicateCircuitNumbers, MissingCableType, MissingWireType, MissingLoadName, NoConnectedElements. Filter by panelName or systemType. Returns issue details with circuit IDs. |
| `revit_export_panel_circuit_list_to_excel` | Exports a panel-organized circuit report to .xlsx. Sheets: Summary, Panel Circuits, Circuit Elements (optional), Health Issues (optional). Returns file path. Columns: Panel, Circuit Number, Load Name, Circuit Id, System Type, Elements Count, Apparent Load, Voltage, Poles, Cable/Wire Type, Comments. |
| `revit_find_circuits_by_element_parameter` | Finds electrical circuits that contain elements matching category and parameter filters. Example uses: find circuits in room 201, find circuits containing devices of type X, find circuits where ELENEA_Osasüsteem = ATS. Returns distinct circuits with matched element IDs. |
| `revit_trace_circuit` | Traces an element or circuit back to its panel. From an element (elementId or useSelection=true): finds its circuit(s) and panel(s). From a circuit (circuitId): finds the panel and optionally connected elements. Returns circuit number, load name, wire type, apparent load, panel name, panel element ID. |
| `revit_check_circuit_parameter_completeness` | Checks required parameters on electrical circuit elements. Returns per-parameter fill rates and circuit IDs with empty values. requiredParameters defaults to [Circuit Number, Load Name, Cable Type]. |
| `revit_select_circuit_elements` | Selects all elements connected to a circuit in the Revit UI. Requires approval. |
| `revit_select_elements_by_panel` | Selects every element connected to any circuit assigned to a panel, in one operation — the fast path for "select all elements on panel X" instead of calling revit_select_circuit_elements once per circuit. Requires panelName or panelElementId. |
| `revit_select_uncircuited_elements` | Selects elements not assigned to any electrical circuit in the Revit UI. Requires approval. |
| `revit_export_circuit_health_to_excel` | Exports circuit QA health issues (missing panel, duplicate numbers, missing cable type, missing load name) to a formatted .xlsx file. Returns the file path. |
| `revit_export_uncircuited_elements_to_excel` | Exports elements not assigned to any electrical circuit to a formatted .xlsx file. Returns the file path. |
| `revit_get_circuits_for_selected_elements` | Returns all electrical circuits for the currently selected Revit elements, de-duplicated across multiple selected elements. |
| `revit_find_elements_on_circuit` | Lists all elements connected to a specific electrical circuit with category, family, type, level, and optional parameter values. |
| `revit_get_circuit_load_summary` | Summarizes circuit apparent loads grouped by Panel, SystemType, CableType, or WireType. |
| `revit_check_panel_utilization` | Checks circuit count, total apparent load, and data quality issues per panel. If panelName is empty, checks all panels. |
| `revit_preview_circuit_numbering` | Previews renumbering proposals for panel circuits without modifying the model. Returns old/new circuit number pairs with willChange flag. |
| `revit_apply_circuit_numbering` | Applies circuit number changes after preview. Requires approval. Runs inside a transaction. |
| `revit_preview_circuit_load_names` | Previews load name proposals for circuits without modifying the model. Uses a template with {ParameterName} placeholders resolved from connected element or circuit parameters. |
| `revit_apply_circuit_load_names` | Applies load name changes to circuits after preview. Requires approval. Runs inside a transaction. |
| `revit_set_circuit_parameters_bulk` | Sets multiple parameters on multiple circuits in a single transaction. Requires approval. Supports String, Integer, Double, and ElementId storage types. |

## Dashboard and panel QA

| Tool | Description |
|---|---|
| `revit_get_electrical_dashboard_summary` | Returns a compact model-wide electrical QA summary: panel/circuit counts, issue breakdown, top problem panels, system type summary, load summary. Accepts: includePanels (bool), includeSystemTypes (bool), includeTopIssues (bool), includeUncircuitedSummary (bool — slower), includeLoadSummary (bool), limit (int). |
| `revit_get_panel_issue_summary` | Returns electrical QA data grouped by panel: circuit count, issue counts per type, total load. Accepts: panelName (optional partial filter), includeCircuitDetails (bool), includeIssueDetails (bool), limit (int). |
| `revit_export_electrical_dashboard_to_excel` | Exports the electrical dashboard summary to an .xlsx file (sheets: Summary, Issue Breakdown, Panel Summary, System Type Summary). Accepts: fileName, includePanelSummary (bool), includeIssueDetails (bool), includeSystemTypeSummary (bool), limit (int). |

## Route and voltage-drop preparation

Length estimates are planning inputs, not a substitute for verified routed lengths. Review assumptions and resistance profiles before using exported data for design decisions.

| Tool | Description |
|---|---|
| `revit_get_circuit_route_assumptions` | Returns the data that would be used to estimate a circuit's length: panel and element model locations (meters), and an assumptions/warnings list. Does not estimate length. Accepts: circuitId (required), includeConnectedElements (bool), includeLocations (bool). |
| `revit_estimate_circuit_length` | Estimates cable length(s) by computing panel-to-element distances. Results are PRELIMINARY. Single circuit: pass circuitId (>0) — returns detail, supports includeElementBreakdown. Batch: omit circuitId and filter by panelName/systemType/circuitIds — returns one row per circuit. method: StraightLineMax, StraightLineSum, ManhattanMax (default), ManhattanSum, NearestNeighborPath. |
| `revit_export_voltage_drop_input_to_excel` | Exports circuit data and estimated lengths for manual voltage-drop calculations to .xlsx (sheets: Summary, Voltage Drop Input, Circuit Elements, Assumptions, Failures). Results are PRELIMINARY. Accepts: circuitIds (long[], optional — overrides other filters), panelName, systemType, method, routingMultiplier (double), fileName, limit. |
| `revit_get_voltage_drop_precheck` | Reports whether circuits have enough data for voltage-drop calculation. Checks voltage, load, cable type, wire type, and location data. Does not calculate voltage drop. Accepts: circuitIds (long[], preferred for bulk) or circuitId (single long), requireCableType (bool), requireVoltage (bool), requireLoad (bool), requireLength (bool). Returns single result for one circuit, array summary for multiple. |

## Fire alarm workflows

| Tool | Description |
|---|---|
| `revit_run_fire_alarm_circuit_preset` | Runs the Fire Alarm Devices circuit preset: collects OST_FireAlarmDevices, groups by Ahela nr. (or custom loop parameter), resolves Seadme Nr. and device type, finds connected circuits, and classifies each loop (AddressableLoop, ConventionalSounderLine, ModuleLoop, Unknown). Accepts: panelName, loopParameterName (default 'Ahela nr.'), deviceNumberParameterName (default 'Seadme Nr.'), deviceTypeParameterName (default 'ELENEA_Nimetus'), descriptionParameterName, includeDeviceList (bool), includeCircuitInfo (bool), allowDeviceNumberXXX (bool), limit. |
| `revit_export_fire_alarm_circuit_preset_to_excel` | Exports fire alarm circuit preset results to .xlsx (sheets: Summary, Loop Summary, Device List, Circuit Info, Voltage Drop Input, Warnings). Accepts: panelName, loopParameterName, deviceTypeParameterName, includeVoltageDropInput (bool), sounderCurrentMilliAmps (double), fallbackResistanceOhmPerMeter (double), fileName, limit. |
| `revit_get_fire_alarm_visualization_data` | Returns structured fire alarm data for diagram/spatial visualization, grouped by Ahela nr. Each loop contains device list with element IDs, levels, device types, and model coordinates. Accepts: panelName, loopParameterName (default 'Ahela nr.'), deviceTypeParameterName, limit. |
| `revit_get_fire_alarm_voltage_drop_summary` | Returns preliminary voltage-drop (sounder lines) or loop resistance (addressable loops) estimates for fire alarm circuits. Uses cable resistance profiles or fallback. Accepts: panelName, loopParameterName, deviceTypeParameterName, sounderCurrentMilliAmps (default 50), sounderSupplyVoltage (default 24), minimumSounderVoltage (default 18), addressableLoopMaxResistanceOhm (default 120), fallbackResistanceOhmPerMeter (default 0.035), limit. |
| `revit_list_cable_resistance_profiles` | Lists all configured cable resistance profiles from %AppData%\RKTools\RevitMCP\electrical-cable-profiles.json. Returns profile name, description, and resistance Ω/m. Default profiles are created on first use. |
| `revit_get_matching_cable_resistance_profile` | Returns the cable resistance profile that matches the given cable type name (case-insensitive Contains match), or indicates no match. Accepts: cableTypeName (required). |

## Safe operating pattern

Discover panels, circuits, cable types, and compatible elements first. Use preview tools for numbering, load naming, and patch-panel assignments. All model changes run in a Revit transaction and eligible actions enter the approval queue.
