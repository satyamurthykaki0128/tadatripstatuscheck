<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Trip Status Checker</title>
  <style>
    body {
      font-family: "Poppins", sans-serif;
      background: linear-gradient(135deg, #007bff, #00d4ff);
      height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .container {
      background: white;
      padding: 30px;
      border-radius: 15px;
      box-shadow: 0 0 15px rgba(0,0,0,0.3);
      width: 370px;
      text-align: center;
    }
    h2 {
      color: #333;
      margin-bottom: 20px;
    }
    input {
      width: 90%;
      padding: 10px;
      margin: 8px 0;
      border: 1px solid #ccc;
      border-radius: 8px;
    }
    button {
      width: 95%;
      padding: 10px;
      background-color: #007bff;
      color: white;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      margin-top: 10px;
    }
    button:hover {
      background-color: #0056b3;
    }
    .result {
      margin-top: 20px;
      background: #f7f7f7;
      padding: 15px;
      border-radius: 8px;
      display: none;
      text-align: left;
      box-shadow: 0 0 5px rgba(0,0,0,0.1);
    }
    .photo {
      display: flex;
      justify-content: center;
      margin-bottom: 15px;
    }
    .photo img {
      width: 120px;
      height: 120px;
      border-radius: 50%;
      object-fit: cover;
      border: 3px solid #007bff;
    }
    .error {
      color: red;
      margin-top: 10px;
      font-weight: 500;
    }
  </style>
</head>
<body>
  <div class="container">
    <h2>Trip Status Checker</h2>
    <input type="text" id="fullname" placeholder="Enter Full Name">
    <input type="text" id="phone" placeholder="Enter Phone Number">
    <button onclick="checkStatus()">Check Status</button>
    <div class="error" id="error"></div>
    <div class="result" id="result"></div>
  </div>

  <script>
    // 🔹 Fake passenger database with photos
    const tripData = [
      {
        name: "Satyamurthy Kaki",
        phone: "9876543210",
        amountPaid: "₹5,000",
        paidDate: "10 Oct 2025",
        validity: "Valid till 31 Oct 2025",
        destination: "Goa",
        photo: "https://i.postimg.cc/mr5Crc4B/user1.jpg"
      },
      {
        name: "Rahul Sharma",
        phone: "9999999999",
        amountPaid: "₹8,500",
        paidDate: "15 Oct 2025",
        validity: "Valid till 2 Nov 2025",
        destination: "Ooty",
        photo: "https://i.postimg.cc/9M6b9dbZ/user2.jpg"
      },
      {
        name: "Priya Reddy",
        phone: "8888888888",
        amountPaid: "₹6,200",
        paidDate: "12 Oct 2025",
        validity: "Valid till 29 Oct 2025",
        destination: "Manali",
        photo: "https://i.postimg.cc/3xYpGgGp/user3.jpg"
      }
    ];

    function checkStatus() {
      const name = document.getElementById("fullname").value.trim().toLowerCase();
      const phone = document.getElementById("phone").value.trim();
      const error = document.getElementById("error");
      const result = document.getElementById("result");

      error.textContent = "";
      result.style.display = "none";

      if (!name || !phone) {
        error.textContent = "Please enter both name and phone number!";
        return;
      }

      const passenger = tripData.find(
        p => p.name.toLowerCase() === name && p.phone === phone
      );

      if (!passenger) {
        error.textContent = "❌ No trip record found for given details!";
      } else {
        result.innerHTML = `
          <div class="photo"><img src="${passenger.photo}" alt="Passenger Photo"></div>
          <strong>Passenger:</strong> ${passenger.name}<br>
          <strong>Phone:</strong> ${passenger.phone}<br>
          <strong>Destination:</strong> ${passenger.destination}<br>
          <strong>Amount Paid:</strong> ${passenger.amountPaid}<br>
          <strong>Paid Date:</strong> ${passenger.paidDate}<br>
          <strong>Validity:</strong> ${passenger.validity}
        `;
        result.style.display = "block";
      }
    }
  </script>
</body>
</html>
