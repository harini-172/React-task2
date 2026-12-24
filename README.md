# React-task2
App.jsx

import React, { useState } from 'react';
import './App.css';

function App() {

  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [errors, setErrors] = useState({});
  const [success, setSuccess] = useState("");

  const handleSubmit = (e) => {
    e.preventDefault();

    let newErrors = {};

    if (email === "") {
      newErrors.email = "Email is required";
    } 
    else if (!email.includes("@")) {
      newErrors.email = "Enter a valid email";
    }

    if (password === "") {
      newErrors.password = "Password is required";
    }
    else if (password.length < 6) {
      newErrors.password = "Password must be at least 6 characters";
    }

    setErrors(newErrors);

    if (Object.keys(newErrors).length === 0) {
      setSuccess("Login Successful!");
    } else {
      setSuccess("");
    }
  };

  return (
    <div className="container">
      <form onSubmit={handleSubmit}>

        <h2>Login Form</h2>

        <label>Email</label>
        <input
          type="text"
          placeholder="Enter your email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
        />
        <p className="error">{errors.email}</p>

        <label>Password</label>
        <input
          type="password"
          placeholder="Enter your password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
        />
        <p className="error">{errors.password}</p>

        <button type="submit">Login</button>

        <p className="success">{success}</p>

      </form>
    </div>
  );
}

export default App;
App.css

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background: #e8efff;
}

.container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}

form {
  background: white;
  padding: 30px;
  width: 350px;
  border-radius: 12px;
  box-shadow: 0 4px 15px rgba(0,0,0,0.15);
}

h2 {
  text-align: center;
  margin-bottom: 20px;
  color: #333;
}

label {
  display: block;
  margin: 12px 0 5px;
  font-weight: bold;
}

input {
  width: 100%;
  padding: 11px;
  border: 1px solid #ccc;
  border-radius: 5px;
  outline: none;
}

input:focus {
  border-color: #4169e1;
}

.error {
  color: red;
  font-size: 12px;
  margin-top: 5px;
}

.success {
  color: green;
  text-align: center;
  margin-top: 15px;
  font-weight: bold;
}

button {
  width: 100%;
  padding: 12px;
  margin-top: 15px;
  background: #4169e1;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  font-size: 16px;
}

button:hover {
  background: #2748a5;
}
