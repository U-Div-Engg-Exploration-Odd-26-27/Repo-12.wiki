
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Team 12 - Product Architecture</title>

<style>
* {
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #ffffff;
    margin: 15px;
    color: #000;
}

.sheet {
    width: 100%;
    overflow-x: auto;
}

table {
    border-collapse: collapse;
    width: 1800px;
    table-layout: fixed;
    font-size: 12px;
}

td, th {
    border: 1px solid #9aa9bd;
    padding: 7px;
    vertical-align: middle;
}

.team {
    background: #d9e2f3;
    text-align: center;
    font-size: 18px;
    font-weight: bold;
    padding: 15px;
}

.main-heading {
    background: #d9e2f3;
    font-weight: bold;
    color: #333;
}

.activity {
    background: #d9e8fa;
    font-weight: bold;
    padding: 10px;
}

.functional {
    background: #e9e6ce;
    vertical-align: top;
    height: 330px;
    padding: 15px;
}

.functional h3 {
    text-align: center;
    font-size: 14px;
    font-weight: normal;
}

.functional p {
    margin-top: 30px;
    line-height: 1.8;
}

.subsystem {
    color: red;
    font-weight: bold;
}

.list-table td {
    background: #dce8f8;
}

.interaction td {
    background: #dce6f4;
}

.interaction th {
    background: #d5e1f1;
}

.interaction-title {
    font-weight: bold;
    background: #dce6f4;
}

.label {
    font-weight: bold;
    width: 100px;
}

.gap td {
    height: 20px;
    border: none;
}

.center {
    text-align: center;
}

</style>
</head>

<body>

<div class="sheet">

<table>

<!-- TEAM NAME -->
<tr>
<td colspan="12" class="team">Team-12</td>
</tr>

<tr>
<td colspan="12" class="activity">
Product Architecture -<br>
Activity 2 (2.1 & 2.2) - 20 mins
</td>
</tr>

<!-- MAIN CONTENT -->
<tr>

<!-- ACTIVITY 2.1 -->
<td colspan="4" rowspan="2" class="functional">

<table width="100%">
<tr>
<td>
<h3>SUBSYSTEM 1</h3>
<h3>Feeding and Shredding</h3>

<p>
1. Load/feed waste<br>
2. Shred organic waste
</p>

<p>
These functions are grouped together because waste is first loaded and then shredded. They are directly connected in the process.
</p>
</td>

<td>
<h3>SUBSYSTEM 2</h3>
<h3>Mixing, Aeration and Odour Control</h3>

<p>
3. Mix and aerate<br>
4. Control odour
</p>

<p>
These functions are grouped together because after shredding, the waste needs mixing and proper aeration. Aeration also helps in controlling odour.
</p>
</td>

<td>
<h3>SUBSYSTEM 3</h3>
<h3>Collection and Monitoring</h3>

<p>
5. Collect compost<br>
6. Monitor composting
</p>

<p>
These functions are grouped together because the system needs to monitor the composting process and finally collect the produced compost.
</p>
</td>
</tr>
</table>

</td>

<!-- ACTIVITY 2.2 -->
<td colspan="3" class="activity center">
Activity 2.2 - Subsystem List
</td>

<!-- ACTIVITY 3 -->
<td colspan="5" class="activity center">
Activity 3 - 15 mins
</td>

</tr>

<tr>
<td colspan="3">

<table class="list-table" width="100%">
<tr>
<th>Sl. No.</th>
<th>Subsystem</th>
</tr>

<tr>
<td class="center">1</td>
<td>Feeding and Shredding Subsystems</td>
</tr>

<tr>
<td class="center">2</td>
<td>Mixing and Aeration Subsystems</td>
</tr>

<tr>
<td class="center">3</td>
<td>Compost Collection Subsystem</td>
</tr>
</table>

</td>

<td colspan="5">

<table class="interaction" width="100%">
<tr>
<th>Subsystem 1</th>
<th>Subsystem 2</th>
<th>Subsystem 3</th>
<th>Interaction Details</th>
</tr>

<tr>
<td class="subsystem">Spatial</td>
<td>Shredding unit is placed before the mixing chamber</td>
<td>Monitoring sensors are placed near the processing chamber</td>
<td>Subsystem 1 is upstream of Subsystem 2 and connects directly to the mixing stage.</td>
</tr>

<tr>
<td class="subsystem">Data</td>
<td>Shredder operation signal is sent to the control system</td>
<td>Sensor data is sent to the control system</td>
<td>Subsystem status and sensor data are sent to the control system.</td>
</tr>

<tr>
<td class="subsystem">Material</td>
<td>Shredded organic waste is transferred to the mixing chamber</td>
<td>Organic waste enters the system and is processed into compost</td>
<td>Shredded waste moves from Subsystem 1 to Subsystem 2 for mixing.</td>
</tr>
</table>

</td>
</tr>

<!-- SPACE -->
<tr class="gap"><td colspan="12"></td></tr>

<!-- SUBSYSTEM 2 INTERACTION -->
<tr>
<td colspan="7"></td>
<td colspan="5">

<table class="interaction" width="100%">
<tr>
<th>Subsystem 2</th>
<th>Subsystem 1</th>
<th>Subsystem 3</th>
<th>Interaction Details</th>
</tr>

<tr>
<td class="subsystem">Spatial</td>
<td>Mixing chamber is located after shredding unit</td>
<td>Collection chamber is located after the mixing chamber</td>
<td>Subsystem 2 is upstream of Subsystem 3; collection follows mixing.</td>
</tr>

<tr>
<td class="subsystem">Data</td>
<td>Mixing is controlled by control system</td>
<td>Temperature and moisture data is transmitted from sensors to control system</td>
<td>Mixing is controlled and process data is monitored by the control system.</td>
</tr>

<tr>
<td class="subsystem">Material</td>
<td>Shredded waste enters the mixing chamber</td>
<td>Compost moves from mixing chamber to collection section</td>
<td>Processed compost moves from the mixing chamber to collection.</td>
</tr>
</table>

</td>
</tr>

<!-- SPACE -->
<tr class="gap"><td colspan="12"></td></tr>

<!-- SUBSYSTEM 3 INTERACTION -->
<tr>
<td colspan="7"></td>
<td colspan="5">

<table class="interaction" width="100%">
<tr>
<th>Subsystem 3</th>
<th>Subsystem 1</th>
<th>Subsystem 2</th>
<th>Interaction Details</th>
</tr>

<tr>
<td class="subsystem">Spatial</td>
<td>Monitoring components are connected to the feeding unit</td>
<td>Monitoring sensors are positioned near the mixing chambers</td>
<td>Monitoring components connect the feeding and mixing stages.</td>
</tr>

<tr>
<td class="subsystem">Data</td>
<td>Monitoring information is controlled by control system</td>
<td>Temperature and moisture information is collected by sensors</td>
<td>Temperature/moisture data is collected and sent to the control system.</td>
</tr>

<tr>
<td class="subsystem">Material</td>
<td>Organic waste is supplied to the processing system</td>
<td>Compost moves from the mixing chamber towards collection</td>
<td>Waste enters through feeding; processed compost moves to collection.</td>
</tr>
</table>

</td>
</tr>

</table>

</div>

</body>
</html>
