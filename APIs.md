*/join*

sample

http://cosmosworld.cafe24.com:9999/join?name=john&color=red&type=sports_car

{
control: [
0,
0
],
carpos: [
0,
0,
0,
0
],
token: "14653",
result: "success",
carinfo: [
"john",
"red",
"sports_car"
]
}

*/car_pos*
 
http://cosmosworld.cafe24.com:9999/car_pos

{
14653: [
0,
0,
0,
0
]
}


*/car_info*

http://cosmosworld.cafe24.com:9999/car_info

{
14653: [
"john",
"red",
"sports_car"
]
}


*/car_control*

http://cosmosworld.cafe24.com:9999/car_control

{
14653: [
"10",
"2"
]
}


*/drive*

http://cosmosworld.cafe24.com:9999/drive?token=14653&angle=10&accel=2

{
control: [
"10",
"2"
],
carpos: [
0,
0,
0,
0
],
result: "success",
carinfo: [
"john",
"red",
"sports_car"
]
}