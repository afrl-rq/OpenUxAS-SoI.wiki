<h2 id="automationrequestvalidatorservice">AutomationRequestValidatorService</h2>
<p>This service provides a simple sanity check on external automation requests. It also queues requests and tags them with unique identifiers, feeding them into the system one at a time.</p>
<p>This service has two states: <strong>idle</strong> and <strong>busy</strong>. In both states, when a non <em>AutomationRequest</em> message is received, a local memory store is updated to maintain a list of all available tasks, vehicle configurations, vehicle states, zones, and operating regions.</p>
<p>Upon reception of an <em>AutomationRequest</em> message, this service ensures that such a request can be carried out by checking its local memory store for existence of the requested vehicles, tasks, and operating region. If the request includes vehicles, tasks, or an operating region that has not previously been defined, this service will publish an error message.</p>
<p>Upon determination that the <em>AutomationRequest</em> includes only vehicles, tasks, and an operating region that have previously been defined, this service creates a <em>UniqueAutomationRequest</em> with a previously unused unique identifier. If in the <strong>idle</strong> state, this service will immediately publish the <em>UniqueAutomationRequest</em> message and transition to the <strong>busy</strong> state. If already in the <strong>busy</strong> state, the <em>UniqueAutomationRequest</em> will be added to the end of a queue.</p>
<p>When this service receives either an error message (indicating that the <em>UniqueAutomationRequest</em> cannot be fulfilled or a corresponding <em>UniqueAutomationResponse</em>), it will publish the same message. If in the <strong>idle</strong> state, it will remain in the <strong>idle</strong> state. If in the <strong>busy</strong> state, it will remove from the queue the request that was just fulfilled and then send the next <em>UniqueAutomationRequest</em> in the queue. If the queue is empty, this service transitions back to the <strong>idle</strong> state.</p>
<p>This service also includes a parameter that allows an optional <em>timeout</em> value to be set. When a <em>UniqueAutomationRequest</em> is published, a timer begins. If the <em>timeout</em> has been reached before a <em>UniqueAutomationResponse</em> is received, an error is assumed to have occured and this service removes the pending <em>UniqueAutomationRequest</em> from the queue and attempts to send the next in the queue or transition to <strong>idle</strong> if the queue is empty.</p>
<table>
<caption>Table of messages that the <em>AutomationRequestValidatorService</em> receives and processes.</caption>
<colgroup>
<col width="31%" />
<col width="68%" />
</colgroup>
<thead>
<tr class="header">
<th>Message Subscription</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><em>AutomationRequest</em></p></td>
<td><p>Primary message to request a set of Tasks to be completed by a set of vehicles in a particular airspace configuration (described by an <em>OperatingRegion</em>).</p></td>
</tr>
<tr class="even">
<td><p><em>EntityConfiguration</em></p></td>
<td><p>Vehicle capabilities (e.g. allowable speeds) are described by entity configuration messages. Any vehicle requested in an <em>AutomationRequest</em> must previously be described by an associated <em>EntityConfiguration</em>.</p></td>
</tr>
<tr class="odd">
<td><p><em>EntityState</em></p></td>
<td><p>Describes the actual state of a vehicle in the system including position, speed, and fuel status. Each vehicle in an <em>AutomationRequest</em> must have reported its state.</p></td>
</tr>
<tr class="even">
<td><p><em>Task</em></p></td>
<td><p>Details a particular task that will be referenced (by ID) in an <em>AutomationRequest</em>.</p></td>
</tr>
<tr class="odd">
<td><p><em>TaskInitialized</em></p></td>
<td><p>Indicates that a particular task is ready to proceed with the task assignment sequence. Each task requested in the <em>AutomationRequest</em> must be initialized before a <em>UniqueAutomationRequest</em> is published.</p></td>
</tr>
<tr class="even">
<td><p><em>KeepOutZone</em></p></td>
<td><p>Polygon description of a region in which vehicles must not travel. If referenced by the <em>OperatingRegion</em> in the <em>AutomationRequest</em>, zone must exist for request to be valid.</p></td>
</tr>
<tr class="odd">
<td><p><em>KeepInZone</em></p></td>
<td><p>Polygon description of a region in which vehicles must remain during travel. If referenced by the <em>OperatingRegion</em> in the <em>AutomationRequest</em>, zone must exist for request to be valid.</p></td>
</tr>
<tr class="even">
<td><p><em>OperatingRegion</em></p></td>
<td><p>Collection of <em>KeepIn</em> and <em>KeepOut</em> zones that describe the allowable space for vehicular travel. Must be defined for <em>AutomationRequest</em> to be valid.</p></td>
</tr>
<tr class="odd">
<td><p><em>UniqueAutomationResponse</em></p></td>
<td><p>Completed response from the rest of the task assignment process. Indicates that the next <em>AutomationRequest</em> is ready to be processed.</p></td>
</tr>
</tbody>
</table>
<table>
<caption>Table of messages that the <em>AutomationRequestValidatorService</em> publishes.</caption>
<colgroup>
<col width="31%" />
<col width="68%" />
</colgroup>
<thead>
<tr class="header">
<th>Message Publication</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><em>UniqueAutomationRequest</em></p></td>
<td><p>A duplicate message to an external <em>AutomationRequest</em> but only published if the request is determined to be valid. Also includes a unique identifier to match to the corresponding response.</p></td>
</tr>
<tr class="even">
<td><p><em>ServiceStatus</em></p></td>
<td><p>Error message when a request is determined to be invalid. Includes human readable error message that highlights which portion of the <em>AutomationRequest</em> was invalid.</p></td>
</tr>
<tr class="odd">
<td><p><em>AutomationResponse</em></p></td>
<td><p>Upon reception of a completed <em>UniqueAutomationResponse</em>, this message is published as a response to the original request.</p></td>
</tr>
</tbody>
</table>
<h2 id="taskmanagerservice">TaskManagerService</h2>
<p>The <em>TaskManagerService</em> is a very straight-forward service. Upon reception of a Task message, it will send the appropriate <em>CreateNewService</em> message. To do so, it catalogues all entity configurations and current states; areas, lines, and points of interest; and current waypoint paths for each vehicle. This information is stored in local memory and appended as part of the <em>CreateNewService</em> message which allows new Tasks to immediately be informed of all relevant information needed to carry out a Task.</p>
<p>When <em>TaskManagerService</em> receives a <em>RemoveTasks</em> message, it will form the appropriate <em>KillService</em> message to properly destroy the service that was created to fulfill the original Task.</p>
<table>
<caption>Table of messages that the <em>TaskManagerService</em> receives and processes.</caption>
<colgroup>
<col width="31%" />
<col width="68%" />
</colgroup>
<thead>
<tr class="header">
<th>Message Subscription</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><em>Task</em></p></td>
<td><p>Primary message that describes a particular task. The task manager will make the appropriate service creation message to build a service that directly handles this requested Task.</p></td>
</tr>
<tr class="even">
<td><p><em>RemoveTasks</em></p></td>
<td><p>Indicates that Task is no longer needed and will not be included in future <em>AutomationRequest</em> messages. Task manager will send the proper <em>KillService</em> message to remove the service that was constructed to handle the requested Task.</p></td>
</tr>
<tr class="odd">
<td><p><em>EntityConfiguration</em></p></td>
<td><p>Vehicle capabilities (e.g. allowable speeds) are described by entity configuration messages. New Tasks are informed of all known entities upon creation.</p></td>
</tr>
<tr class="even">
<td><p><em>EntityState</em></p></td>
<td><p>Describes the actual state of a vehicle in the system including position, speed, and fuel status. New Tasks are informed of all known entity states upon creation.</p></td>
</tr>
<tr class="odd">
<td><p><em>AreaOfInterest</em> <em>LineOfInterest</em> <em>PointOfInterest</em></p></td>
<td><p>Describes known geometries of areas, lines, and points. New Tasks are informed of all such named areas upon creation.</p></td>
</tr>
<tr class="even">
<td><p><em>MissionCommand</em></p></td>
<td><p>Describes current set of waypoints that a vehicle is following. New Tasks are informed of all known current waypoint routes upon creation.</p></td>
</tr>
</tbody>
</table>
<table>
<caption>Table of messages that the <em>TaskManagerService</em> publishes.</caption>
<colgroup>
<col width="31%" />
<col width="68%" />
</colgroup>
<thead>
<tr class="header">
<th>Message Publication</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><em>CreateNewService</em></p></td>
<td><p>Primary message published by the Task Manager to dynamically build a new Task from an outside description of such a Task.</p></td>
</tr>
<tr class="even">
<td><p><em>KillService</em></p></td>
<td><p>When Tasks are no longer needed, the Task Manager will correctly clean up and destroy the service that was built to handle the original Task.</p></td>
</tr>
</tbody>
</table>
<h2 id="task">Task</h2>
<p>A <em>Task</em> forms the core functionality of vehicle behavior. It is the point at which a vehicle (or set of vehicles) is dedicated to a singular goal. During <em>Task</em> execution, a wide spectrum of behavior is allowed, including updating waypoints and steering sensors. As part of the core services, this general <em>Task</em> description stands in for all <em>Tasks</em> running in the system.</p>
<p>The general <em>Task</em> interaction with the rest of the task assignment pipeline is complex. It is the aggregation of each <em>Task's</em> possibilities that defines the complexity of the overall mission assignment. These <em>Task</em> possibilities are called <em>options</em> and they describe the precise ways that a <em>Task</em> could unfold. For example, a <em>LineSearchTask</em> could present two options to the system: 1) search the line from East-to-West and 2) search the line from West-to-East. Either is valid and a selection of one of these options that optimizes overall mission efficiency is the role of the assignment service.</p>
<p>A general <em>Task</em> is comprised of up to nine states with each state corresponding to a place in the message sequence that carries out the task assignment pipeline. The states for a <em>Task</em> are:</p>
<ul>
<li><strong>Init</strong>: This is the state that all <em>Tasks</em> start in and remain until all internal initialization is complete. For example, a <em>Task</em> may need to load complex terrain or weather data upon creation and will require some (possibly significant) start-up time. When a <em>Task</em> has completed its internal initialization, it must report transition from this state via the <em>TaskInitialized</em> message.</li>
<li><strong>Idle</strong>: This represents the state of a <em>Task</em> after initialization, but before any requests have been made that include the <em>Task</em>. <em>UniqueAutomationRequest</em> messages trigger a transition from this state into the <strong>SensorRequest</strong> state.</li>
<li><strong>SensorRequest</strong>: When a <em>Task</em> is notified of its inclusion (by noting the presence of its ID in the <em>Tasks</em> list of an <em>UniqueAutomationRequest</em> message), it can request calculations that pertain to the sensors onboard the vehicles that are also included in the <em>UniqueAutomationRequest</em> message. While waiting for a response from the <em>SensorManagerService</em>, a <em>Task</em> is in the <strong>SensorRequest</strong> state and will remain so until the response from the <em>SensorManagerService</em> is received.</li>
<li><strong>OptionRoutes</strong>: After the <em>SensorManagerService</em> has replied with the appropriate sensor calculations, the <em>Task</em> can request waypoints from the <em>RouteAggregatorService</em> that carry out the on-<em>Task</em> goals. For example, an <em>AreaSearchTask</em> can request routes from key surveillance positions that ensure sensor coverage of the entire area. The <em>Task</em> remains in the <strong>OptionRoutes</strong> state until the <em>RouteAggregatorService</em> replies.</li>
<li><strong>OptionsPublished</strong>: When routes are returned to the <em>Task</em>, it will utilize all route and sensor information to identify and publish the applicable <em>TaskOptions</em>. The determination of <em>TaskOptions</em> is key to overall mission performance and vehicle behavior. It is from this list of options that the assignment will select in order to perform this particular <em>Task</em>. After publication of the options, a <em>Task</em> waits in the <strong>OptionsPublished</strong> state until the <em>TaskImplementationRequest</em> message is received, whereupon it switches to <strong>FinalRoutes</strong>.</li>
<li><strong>FinalRoutes</strong>: Upon reception of a <em>TaskImplementationRequest</em>, a <em>Task</em> is informed of the option that was selected by the assignment service. At this point, a <em>Task</em> must create the final set of waypoints that include both <em>enroute</em> and <em>on-task</em> waypoints from the specified vehicle location. The <em>Task</em> is required to create the <em>enroute</em> waypoints since a route refinement is possible, taking advantage of the concrete prior position of the selected vehicle. The <em>Task</em> remains in the <strong>FinalRoutes</strong> state until the route request is fulfilled by the <em>RouteAggregatorService</em>.</li>
<li><strong>OptionSelected</strong>: When the final waypoints are returned from the <em>RouteAggregatorService</em>, the <em>Task</em> publishes a complete <em>TaskImplementationResponse</em> message. A <em>Task</em> will remain in this state until an <em>EntityState</em> message includes this <em>Task</em> ID in its <em>AssociatedTaskList</em>. If during this state, a subsequent <em>UniqueAutomationRequest</em> is made, the <em>Task</em> returns to the <strong>SensorRequest</strong> state and immediately attempts to fulfill the requirements of the new <em>UniqueAutomationRequest</em>. This behavior implies that a <em>Task</em> can only be part of a single <em>AutomationRequest</em> and subsequent requests always override previous requests.</li>
<li><strong>Active</strong>: If the <em>Task</em> is in the <strong>OptionSelected</strong> state and an <em>EntityState</em> message is received which includes the <em>Task</em> ID in the <em>AssociatedTaskList</em>, then the <em>Task</em> switches to the <strong>Active</strong> state and is allowed to publish new waypoints and sensor commands at will. A <em>Task</em> remains in the <strong>Active</strong> state until a subsequent <em>EntityState</em> message does <em>not</em> list the <em>Task</em> ID in its <em>AssociatedTaskList</em>. At which point, a transition to <strong>Completed</strong> is made. Note that a <em>Task</em> can reliquish control indirectly by sending the vehicle to a waypoint not tagged with its own ID. Likewise, it can maintain control indefinitely by ensuring that the vehicle only ever go to a waypoint that includes its ID. If a <em>UniqueAutomationRequest</em> message that includes this <em>Task</em> ID is received in the <strong>Active</strong> state, it transitions to the <strong>Completed</strong> state.</li>
<li><strong>Completed</strong>: In this state, the <em>Task</em> publishes a <em>TaskComplete</em> message and then immediately transitions to the <strong>Idle</strong> state.</li>
</ul>
<table>
<caption>Table of messages that a general <em>Task</em> receives and processes.</caption>
<colgroup>
<col width="31%" />
<col width="68%" />
</colgroup>
<thead>
<tr class="header">
<th>Message Subscription</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><em>UniqueAutomationRequest</em></p></td>
<td><p>Indicates which <em>Tasks</em> are to be considered as well as the set of vehicles that can be used to fulfill those <em>Tasks</em>. Upon reception of this message, if a <em>Task</em> ID is included, it will publish <em>TaskPlanOptions</em>.</p></td>
</tr>
<tr class="even">
<td><p><em>TaskImplementationRequest</em></p></td>
<td><p>After an assignment has been made, each <em>Task</em> involved is requested to build the final set of waypoints that complete the <em>Task</em> and corresponding selected option. A <em>Task</em> must build the route <strong>to</strong> the <em>Task</em> as well as waypoints that implement the <em>Task</em>. For each on-task waypoint, the <em>AssociatedTaskList</em> must include the <em>Task</em> ID.</p></td>
</tr>
<tr class="odd">
<td><p><em>EntityConfiguration</em></p></td>
<td><p>Vehicle capabilities (e.g. allowable speeds) are described by entity configuration messages. <em>Tasks</em> can reason over sensor and vehicle capabilites to present the proper options to other parts of the system. If a vehicle does not have the capability to fulfill the <em>Task</em> (e.g. does not have a proper sensor), then the <em>Task</em> shall not include that vehicle ID in the list of eligible entities reported as part of an option.</p></td>
</tr>
<tr class="even">
<td><p><em>EntityState</em></p></td>
<td><p>Describes the actual state of a vehicle in the system including position, speed, and fuel status. This message is primary feedback mechanism used for <em>Tasks</em> to switch to an <strong>Active</strong> state. When a <em>Task</em> ID is listed in the <em>AssociatedTaskList</em> of an <em>EntityState</em> message, the <em>Task</em> is allowed to update waypoints and sensor commands at will.</p></td>
</tr>
<tr class="odd">
<td><p><em>RouteResponse</em></p></td>
<td><p>Collection of route plans that fulfill a set of requests for navigation through an <em>OperatingRegion</em>. A <em>Task</em> must request the waypoints to route a vehicle from its last to the start of the <em>Task</em>. Additionally, this message can be used to obtain on-task waypoints.</p></td>
</tr>
</tbody>
</table>
<table>
<caption>Table of messages that a general <em>Task</em> publishes.</caption>
<colgroup>
<col width="31%" />
<col width="68%" />
</colgroup>
<thead>
<tr class="header">
<th>Message Publication</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><em>TaskPlanOptions</em></p></td>
<td><p>Primary message published by a <em>Task</em> to indicate the potential different ways a <em>Task</em> could be completed. Each possible way to fulfill a <em>Task</em> is listed as an <em>option</em>. <em>TaskOptions</em> can also be related to each other via Process Algebra.</p></td>
</tr>
<tr class="even">
<td><p><em>TaskImplementationResponse</em></p></td>
<td><p>Primary message published by a <em>Task</em> that reports the final set of waypoints to both navigate the selected vehicle to the <em>Task</em> as well as the waypoints necessary to complete the <em>Task</em> using the selected option.</p></td>
</tr>
<tr class="odd">
<td><p><em>RouteRequest</em></p></td>
<td><p>Collection of route plan requests to leverage the route planner capability of constructing waypoints that adhere to the designated <em>OperatingRegion</em>. This request is made for waypoints en-route to the <em>Task</em> as well as on-task waypoints.</p></td>
</tr>
<tr class="even">
<td><p><em>VehicleActionCommand</em></p></td>
<td><p>When a <em>Task</em> is <strong>Active</strong>, it is allowed to update sensor navigation commands to on-task vehicles. This message is used to directly command the vehicle to use the updated behaviors calculated by the <em>Task</em>.</p></td>
</tr>
<tr class="odd">
<td><p><em>TaskComplete</em></p></td>
<td><p>Once a <em>Task</em> has met its goal or if a vehicle reports that it is no longer on-task, a previously <strong>Active</strong> <em>Task</em> must send a <em>TaskComplete</em> message to inform the system of this change.</p></td>
</tr>
</tbody>
</table>
<h2 id="routeplannervisibilityservice">RoutePlannerVisibilityService</h2>
<p>The <em>RoutePlannerVisibilityService</em> is a service that provides route planning using a visibility heuristic. One of the fundamental architectural decisions in UxAS is separation of route planning from task assignment. This service is an example of a route planning service for aircraft. Ground vehicle route planning (based on Open Street Maps data) can be found in the <em>OsmPlannerService</em>.</p>
<p>The design of the <em>RoutePlannerVisibilityService</em> message interface is intended to be as simple as possible: a route planning service considers routes only in fixed environments for known vehicles and handles requests for single vehicles. The logic necessary to plan for multiple (possibly heterogeneous) vehicles is handled in the <em>RouteAggregatorService</em>.</p>
<p>In two dimensional environments composed of polygons, the shortest distance between points lies on the visibility graph. The <em>RoutePlannerVisibilityService</em> creates such a graph and, upon request, adds desired start/end locations to quickly approximate a distance-optimal route through the environment. With the straight-line route created by the searching the visibility graph, a smoothing operation is applied to ensure that minimum turn rate constraints of vehicles are satisfied. Note, this smoothing operation can violate the prescribed keep-out zones and is not guaranteed to smooth arbitrary straight-line routes (in particular, path segments shorter than the minimum turn radius can be problematic).</p>
<p>Due to the need to search over many possible orderings of <em>Tasks</em> during an assignment calculation, the route planner must very quickly compute routes. Even for small problems, hundreds of routes must be calculated before the assignment algorithm can start searching over the possible ordering. For this reason it is imperative that the route planner be responsive and efficient.</p>
<table>
<caption>Table of messages that the <em>RoutePlannerVisibilityService</em> receives and processes.</caption>
<colgroup>
<col width="31%" />
<col width="68%" />
</colgroup>
<thead>
<tr class="header">
<th>Message Subscription</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><em>RoutePlanRequest</em></p></td>
<td><p>Primary message that describes a route plan request. A request considers only a single vehicle in a single <em>OperatingRegion</em> although it can request multiple pairs of start and end locations with a single message.</p></td>
</tr>
<tr class="even">
<td><p><em>KeepOutZone</em></p></td>
<td><p>Polygon description of a region in which vehicles must not travel. This service will track all <em>KeepOutZones</em> to compose them upon reception of an <em>OperatingRegion</em>.</p></td>
</tr>
<tr class="odd">
<td><p><em>KeepInZone</em></p></td>
<td><p>Polygon description of a region in which vehicles must remain during travel. This service will track all <em>KeepInZones</em> to compose them upon reception of an <em>OperatingRegion</em>.</p></td>
</tr>
<tr class="even">
<td><p><em>OperatingRegion</em></p></td>
<td><p>Collection of <em>KeepIn</em> and <em>KeepOut</em> zones that describe the allowable space for vehicular travel. When received, this service creates a visibility graph considering the zones referenced by this <em>OperatingRegion</em>. Upon <em>RoutePlanRequest</em> the visibility graph corresponding to the <em>OperatingRegion</em> ID is retreived and manipulated to add start/end locations and perform the shortest path search.</p></td>
</tr>
<tr class="odd">
<td><p><em>EntityConfiguration</em></p></td>
<td><p>Vehicle capabilities (e.g. allowable speeds) are described by entity configuration messages. This service calculates the minimum turn radius of the entity by using the max bank angle and nominal speed. Requested routes are then returned at the nominal speed and with turns approximating the minimum turn radius.</p></td>
</tr>
<tr class="even">
<td><p>&quot;AircraftPathPlanner&quot;</p></td>
<td><p>In addition to subscribing to the above broadcasted messages, this service also subscribes to the group mailbox for path planners that service aircraft requests. Upon reception of a message on this channel, the service will check for one of the above messages and process it as if it came from over the broadcast channel. In either case, the return message always uses return-to-sender addressing.</p></td>
</tr>
</tbody>
</table>
<table>
<caption>Table of messages that the <em>RoutePlannerVisibilityService</em> publishes.</caption>
<colgroup>
<col width="31%" />
<col width="68%" />
</colgroup>
<thead>
<tr class="header">
<th>Message Publication</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><em>RoutePlanResponse</em></p></td>
<td><p>This message contains the waypoints and time cost that fulfills the route request. This message is the only one published by the <em>RoutePlannerVisibilityService</em> and is always sent using the return-to-sender addressing which ensures that only the original requester receives the response.</p></td>
</tr>
</tbody>
</table>
<h2 id="routeaggregatorservice">RouteAggregatorService</h2>
<h2 id="assignmenttreebranchboundservice">AssignmentTreeBranchBoundService</h2>
<h2 id="planbuilderservice">PlanBuilderService</h2>
