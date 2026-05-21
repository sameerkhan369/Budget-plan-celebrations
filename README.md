# Budget-plan-celebrations
AI-based budget celebration planner for organizing affordable events with smart food and expense recommendations.
<!DOCTYPE html>
<html>
<head>
  <title>Budget Plan Celebrations</title>
  <style>
    body{
      font-family: Arial;
      background:#f4f4f4;
      padding:40px;
    }

    .container{
      background:white;
      max-width:400px;
      margin:auto;
      padding:20px;
      border-radius:10px;
      box-shadow:0 0 10px rgba(0,0,0,0.1);
    }

    h2{
      text-align:center;
    }

    input, select, button{
      width:100%;
      padding:10px;
      margin-top:10px;
      border-radius:5px;
      border:1px solid #ccc;
    }

    button{
      background:#ff5200;
      color:white;
      border:none;
      cursor:pointer;
    }

    button:hover{
      background:#e64a00;
    }

    #result{
      margin-top:20px;
      background:#fafafa;
      padding:15px;
      border-radius:5px;
    }
  </style>
</head>

<body>

<div class="container">
  <h2>Budget Plan Celebrations</h2>

  <input type="number" id="budget" placeholder="Enter Budget">

  <input type="number" id="guests" placeholder="Number of Guests">

  <select id="event">
    <option>Birthday</option>
    <option>Anniversary</option>
    <option>Party</option>
    <option>Get Together</option>
  </select>

  <button onclick="generatePlan()">Generate Plan</button>

  <div id="result"></div>
</div>

<script>

function generatePlan(){

  let budget = document.getElementById("budget").value;
  let guests = document.getElementById("guests").value;
  let event = document.getElementById("event").value;

  let food = budget * 0.6;
  let cake = budget * 0.2;
  let decoration = budget * 0.15;
  let remaining = budget - (food + cake + decoration);

  document.getElementById("result").innerHTML = `
    <h3>${event} Plan</h3>
    <p>Guests: ${guests}</p>
    <p>Food Budget: ₹${food}</p>
    <p>Cake Budget: ₹${cake}</p>
    <p>Decoration Budget: ₹${decoration}</p>
    <p>Remaining Amount: ₹${remaining}</p>
  `;
}

</script>

</body>
</html>
