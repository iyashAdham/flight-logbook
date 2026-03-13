# flight-logbook
<!DOCTYPE html>
<html>
<head>

<title>Pilot Flight Logbook</title>

<meta name="viewport" content="width=device-width, initial-scale=1">

<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"/>

<style>

body{
background:#0b0f18;
color:#00e6ff;
font-family:Arial;
text-align:center;
}

h1{
color:#00e6ff;
}

input,button{
padding:10px;
margin:5px;
border-radius:5px;
border:none;
}

button{
background:#00e6ff;
color:black;
font-weight:bold;
}

table{
width:95%;
margin:auto;
margin-top:20px;
border-collapse:collapse;
color:white;
}

th,td{
border:1px solid #00e6ff;
padding:8px;
}

#map{
height:400px;
width:95%;
margin:auto;
margin-top:20px;
}

</style>

</head>

<body>

<h1>✈️ Pilot Flight Logbook</h1>

<h3>Add Sector</h3>

<input type="date" id="date">

<input list="airports" id="from" placeholder="From Airport">
<input list="airports" id="to" placeholder="To Airport">

<datalist id="airports">

<option value="MLE">
<option value="DXB">
<option value="DOH">
<option value="SIN">
<option value="BKK">
<option value="KUL">
<option value="LHR">
<option value="HND">
<option value="NRT">

</datalist>

<input type="text" id="aircraft" placeholder="Aircraft">

<input type="time" id="off">
<input type="time" id="on">

<button onclick="addFlight()">Add Flight</button>

<h2>Total Hours: <span id="hours">0:00</span></h2>
<h2>Total Sectors: <span id="sectors">0</span></h2>

<table id="logbook">

<tr>
<th>Date</th>
<th>Aircraft</th>
<th>Route</th>
<th>Time</th>
</tr>

</table>

<div id="map"></div>

<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

<script>

let flights = JSON.parse(localStorage.getItem("flights")) || []

let airports={
MLE:[4.191,73.529],
DXB:[25.253,55.365],
DOH:[25.273,51.608],
SIN:[1.364,103.991],
BKK:[13.690,100.750],
KUL:[2.745,101.709],
LHR:[51.470,-0.454],
HND:[35.549,139.779],
NRT:[35.772,140.392]
}

let map = L.map('map').setView([20,0],2)

L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png',{
maxZoom:18
}).addTo(map)

function render(){

let table=document.getElementById("logbook")

table.innerHTML=`<tr>
<th>Date</th>
<th>Aircraft</th>
<th>Route</th>
<th>Time</th>
</tr>`

let totalMinutes=0

flights.forEach(f=>{

let row=table.insertRow()

row.insertCell(0).innerText=f.date
row.insertCell(1).innerText=f.aircraft
row.insertCell(2).innerText=f.from+"-"+f.to
row.insertCell(3).innerText=f.time

totalMinutes+=f.minutes

if(airports[f.from] && airports[f.to]){

let line = L.polyline(
[airports[f.from],airports[f.to]],
{color:'cyan'}
).addTo(map)

}

})

let hours=Math.floor(totalMinutes/60)
let mins=totalMinutes%60

document.getElementById("hours").innerText=
hours+":"+mins.toString().padStart(2,'0')

document.getElementById("sectors").innerText=flights.length

}

function addFlight(){

let date=document.getElementById("date").value
let aircraft=document.getElementById("aircraft").value
let from=document.getElementById("from").value
let to=document.getElementById("to").value
let off=document.getElementById("off").value
let on=document.getElementById("on").value

let offTime=new Date("1970-01-01T"+off+":00")
let onTime=new Date("1970-01-01T"+on+":00")

let minutes=(onTime-offTime)/60000

if(minutes<0) minutes+=1440

let h=Math.floor(minutes/60)
let m=Math.round(minutes%60)

let flight={
date,
aircraft,
from,
to,
minutes,
time:h+":"+m.toString().padStart(2,'0')
}

flights.push(flight)

localStorage.setItem("flights",JSON.stringify(flights))

location.reload()

}

render()

</script>

</body>
</html>
