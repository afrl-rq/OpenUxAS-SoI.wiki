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
<p>The <em>RouteAggregatorService</em> fills two primary roles: 1) it acts as a helper service to make route requests for large numbers of heterogenous vehicles; and 2) it constructs the task-to-task route-cost table that is used by the assignment service to order the tasks as efficiently as possible. Each functional role acts independently and can be modeled as two different state machines.</p>
<p>The <em>Aggregator</em> role orchestrates large numbers of route requests (possibly to multiple route planners). This allows other services in the system (such as <em>Tasks</em>) to make a single request for routes and receive a single reply with the complete set of routes for numerous vehicles.</p>
<p>For every aggregate route request (specified by a <em>RouteRequest</em> message), the <em>Aggregator</em> makes a series of <em>RoutePlanRequests</em> to the appropriate route planners (i.e. sending route plan requests for ground vehicles to the ground vehicle planner and route plan requests for aircraft to the aircraft planner). Each request is marked with a request ID and a list of all request IDs that must have matching replies is created. The <em>Aggregator</em> then enters a <strong>pending</strong> state in which all received plan replies are stored and then checked off the list of expected replies. When all of the expected replies have been received, the <em>Aggregator</em> publishes the completed <em>RouteResponse</em> and returns to the <strong>idle</strong> state.</p>
<p>Note that every aggregate route request corresponds to a separate internal checklist of expected responses that will fulfill the original aggregate request. The <em>Aggregator</em> is designed to service each aggregate route request even if a previous one is in the process of being fulfilled. When the <em>Aggregator</em> receives any response from a route planner, it checks each of the many checklists to determine if all expected responses for a particuarl list have been met. In this way, the <em>Aggregator</em> is in a different <strong>pending</strong> state for each aggregate request made to it.</p>
<table>
<caption>Table of messages that the <em>RouteAggregatorService</em> receives and processes in its <em>Aggregator</em> role.</caption>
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
<td><p><em>RouteRequest</em></p></td>
<td><p>Primary message that requests a large number of routes for potentially heterogeneous vehicles. The <em>Aggregator</em> will make a series of <em>RoutePlanRequests</em> to the appropriate planners to fulfill this request.</p></td>
</tr>
<tr class="even">
<td><p><em>EntityConfiguration</em></p></td>
<td><p>Vehicle capabilities (e.g. allowable speeds) are described by entity configuration messages. This service uses the <em>EntityConfiguration</em> to determine which type of vehicle corresponds to a specific ID so that ground planners are used for ground vehicles and air planners are used for aircraft.</p></td>
</tr>
<tr class="odd">
<td><p><em>RoutePlanResponse</em></p></td>
<td><p>This message is the fulfillment of a single vehicle route plan request which the <em>Aggregator</em> catalogues until the complete set of expected responses is received.</p></td>
</tr>
</tbody>
</table>
<table>
<caption>Table of messages that the <em>RouteAggregatorService</em> publishes in its <em>Aggregator</em> role.</caption>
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
<td><p><em>RouteResponse</em></p></td>
<td><p>Once the <em>Aggregator</em> has a complete set of responses collected from the route planners, the message is built as a reply to the original <em>RouteRequest</em>.</p></td>
</tr>
<tr class="even">
<td><p><em>RoutePlanRequest</em></p></td>
<td><p>The <em>Aggregator</em> publishes a series of these requests in order to fulfill an aggregate route request. These messages are published in batch, without waiting for a reply. It is expected that eventually all requests made will be fulfilled.</p></td>
</tr>
</tbody>
</table>
<p>The <em>RouteAggregatorService</em> also acts in the role of creating the <em>AssignmentCostMatrix</em> which is a key input to the assignment service. For simplicity, this role will be labeled as the <em>Collector</em> role. This role is triggered by the <em>UniqueAutomationRequest</em> message and begins the process of collecting a complete set of on-task and between-task costs.</p>
<p>The <em>Collector</em> starts in the <strong>Idle</strong> state and upon reception of a <em>UniqueAutomationRequest</em> message, it creates a list of <em>Task</em> IDs that are involved in the request and then moves to the <strong>OptionsWait</strong> state. In this state, the <em>Collector</em> stores all <em>TaskPlanOptions</em> and matches them to the IDs of the <em>Task</em> IDs that were requested in the <em>UniqueAutomationRequest</em>. When the expected list of <em>Tasks</em> is associated with a corresponding <em>TaskPlanOptions</em>, the <em>Collector</em> moves to the <strong>RoutePending</strong> state. In this state, the <em>Collector</em> makes a series of route plan requests from 1) initial conditions of all vehicles to all tasks and 2) route plans between the end of each <em>Task</em> and start of all other <em>Tasks</em>. Similar to the <em>Aggregator</em>, the <em>Collector</em> creates a checklist of expected route plan responses and uses that checklist to determine when the complete set of routes has been returned from the route planners. The <em>Collector</em> remains in the <strong>RoutePending</strong> state until all route requests have been fulfilled, at which point it collates the responses into a complete <em>AssignmentCostMatrix</em>. The <em>AssignmentCostMatrix</em> message is published and the <em>Collector</em> returns to the <strong>Idle</strong> state.</p>
<p>Note that the <em>AutomationValidatorService</em> ensures that only a single <em>UniqueAutomationRequest</em> is handled by the system at a time. However, the design of the <em>Collector</em> does allow for multiple simultaneous requests as all checklists (for pending route and task option messages) are associated with the unique ID from each <em>UniqueAutomationRequest</em>.</p>
<table>
<caption>Table of messages that the <em>RouteAggregatorService</em> receives and processes in its <em>Collector</em> role.</caption>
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
<td><p>Primary message that initiates the collection of options sent from each <em>Task</em> via the <em>TaskPlanOptions</em> message. A list of all <em>Tasks</em> included in the <em>UniqueAutomationRequest</em> is made upon reception of this message and later used to ensure that all included <em>Tasks</em> have responded.</p></td>
</tr>
<tr class="even">
<td><p><em>TaskPlanOptions</em></p></td>
<td><p>Primary message from <em>Tasks</em> that prescribe available start and end locations for each option as well as cost to complete the option. In the <strong>RoutePending</strong> state, the <em>Collector</em> will use the current location of the vehicle to create paths from each vehicle to each task option and from each task option to every other task option.</p></td>
</tr>
<tr class="odd">
<td><p><em>EntityState</em></p></td>
<td><p>Describes the actual state of a vehicle in the system including position, speed, and fuel status. This message is used to create routes and cost estimates from the associated vehicle position and heading to the task option start locations.</p></td>
</tr>
<tr class="even">
<td><p><em>RoutePlanResponse</em></p></td>
<td><p>This message is the fulfillment of a single vehicle route plan request which the <em>Collector</em> catalogues until the complete set of expected responses is received.</p></td>
</tr>
</tbody>
</table>
<table>
<caption>Table of messages that the <em>RouteAggregatorService</em> publishes in its <em>Collector</em> role.</caption>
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
<td><p><em>AssignmentCostMatrix</em></p></td>
<td><p>Once the <em>Collector</em> has a complete set of <em>TaskPlanOptions</em> as well as routes between tasks and vehicles, this message is built to inform the next step in the task assignment pipeline: the <em>AssignmentTreeBranchBoundService</em>.</p></td>
</tr>
<tr class="even">
<td><p><em>RoutePlanRequest</em></p></td>
<td><p>The <em>Collector</em> publishes a series of these requests in order to compute the vehicle-to-task and task-to-task route costs. These messages are published in batch, without waiting for a reply. It is expected that eventually all requests made will be fulfilled.</p></td>
</tr>
</tbody>
</table>
<h2 id="assignmenttreebranchboundservice">AssignmentTreeBranchBoundService</h2>
<p>The <em>AssignmentTreeBranchBoundService</em> is a service that does the primary computation to determine an efficient ordering and assignment of all <em>Tasks</em> to the available vehicles. The assignment algorithm reasons only at the cost level; in other words, the assignment itself does not directly consider vehicle motion but rather it uses estimates of that motion cost. The cost estimates are provided by the <em>Tasks</em> (for on-task costs) and by the <em>RouteAggregatorService</em> for task-to-task travel costs.</p>
<p>The <em>AssignmentTreeBranchBoundService</em> can be configured to optimize based on cumulative team cost (i.e. sum total of time required from each vehicle) or the maximium time of final task completion (i.e. only the final time of total mission completion is minimized). For either optimization type, this service will first find a feasible solution by executing a depth-first, greedy search. Although it is possible to request a mission for which <strong>no</strong> feasible solution exists, the vast majority of missions are underconstrained and have an exponential (relative to numbers of vehicles and tasks) number of solutions from which an efficient one must be discovered.</p>
<p>After the <em>AssignmentTreeBranchBoundService</em> obtains a greedy solution to the assignment problem, it will continue to search the space of possibilities via backtracking up the tree of possibilities and <em>branching</em> at descision points. The cost of the greedy solution acts as a <em>bound</em> beyond which no solution is be considered. In other words, as more efficient solutions are discovered, any partial solution that exeeds the cost of the current best solution will immediately be abandoned (cut) to focus search effort in the part of the space that could possibly lead to better solutions. In this way, solution search progresses until all possibilities have been exhausted or a pre-determined tree size has been searched. By placing an upper limit on the size of the tree to search, worst-case bounds on computation time can be made to ensure desired responsiveness from the <em>AssignmentTreeBranchBoundService</em>.</p>
<p>General assignment problems do not normally allow for specification of <em>Task</em> relationships. However, the <em>AssignmentTreeBranchBoundService</em> relies on the ability to specify <em>Task</em> relationships via Process Algebra constraints. This enables creation of moderately complex missions from simple atomic <em>Tasks</em>. Adherence to Process Algebra constraints also allows <em>Tasks</em> to describe their <em>option</em> relationships. The Process Algebra relationships of a particular <em>Task</em> option are directly substituted into and replace the original <em>Task</em> in the mission-level Process Algebra specification. Due to the heavy reliance on Process Algebra specifications, any assignment service that replaces <em>AssignmentTreeBranchBoundService</em> must also guarantee satisfaction of such specifications.</p>
<p>The behavior of the <em>AssignmentTreeBranchBoundService</em> is straight-foward. Upon reception of a <em>UniqueAutomationRequest</em>, this service enters the <strong>wait</strong> state and remains in this state until a complete set of <em>TaskPlanOptions</em> and an <em>AssignmentCostMatrix</em> message have been received. In the <strong>wait</strong> state, a running list of the expected <em>TaskPlanOptions</em> is maintained and checked off when received. Upon receiving the <em>AssignmentCostMatrix</em> (which should be received strictly after the <em>TaskPlanOptions</em> due to the behavior of the <em>RouteAggregatorService</em>), this service conducts the branch-and-bound search to determine the proper ordering and assignment of <em>Tasks</em> to vehicles. The results of the optimization are packaged into the <em>TaskAssignmentSummary</em> and published, at which point this service returns to the <strong>idle</strong> state.</p>
<table>
<caption>Table of messages that the <em>AssignmentTreeBranchBoundService</em> receives and processes.</caption>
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
<td><p>Sentinel message that initiates the collection of options sent from each <em>Task</em> via the <em>TaskPlanOptions</em> message. A list of all <em>Tasks</em> included in the <em>UniqueAutomationRequest</em> is made upon reception of this message and later used to ensure that all included <em>Tasks</em> have responded.</p></td>
</tr>
<tr class="even">
<td><p><em>TaskPlanOptions</em></p></td>
<td><p>Primary message from <em>Tasks</em> that prescribe available start and end locations for each option as well as cost to complete the option. In the <strong>wait</strong> state, this service will store all reported options for use in calculating mission cost for vehicles when considering possible assignments.</p></td>
</tr>
<tr class="odd">
<td><p><em>AssignmentCostMatrix</em></p></td>
<td><p>Primary message that initiates the task assignment optimization. This message contains the task-to-task routing cost estimates and is a key factor in determining which vehicle could most efficiently reach a <em>Task</em>. Coupled with the on-task costs captured in the <em>TaskPlanOptions</em>, a complete reasoning over both traveling to and completing a <em>Task</em> can be looked up during the search over possible <em>Task</em> orderings.</p></td>
</tr>
</tbody>
</table>
<table>
<caption>Table of messages that the <em>AssignmentTreeBranchBoundService</em> publishes.</caption>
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
<td><p><em>TaskAssignmentSummary</em></p></td>
<td><p>The singular message published by this service which precisely describes the proper ordering of <em>Tasks</em> and the vehicles that are assigned to complete each <em>Task</em>.</p></td>
</tr>
</tbody>
</table>
<h2 id="planbuilderservice">PlanBuilderService</h2>
