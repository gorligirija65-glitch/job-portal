import { BrowserRouter, Routes, Route, Link, useParams } from "react-router-dom";
import { useState } from "react";

const jobs = [
  {
    id: 1,
    title: "Frontend Developer",
    company: "ABC Company",
    location: "Chennai",
    salary: "5 LPA",
  },
  {
    id: 2,
    title: "Backend Developer",
    company: "XYZ Company",
    location: "Bangalore",
    salary: "7 LPA",
  },
  {
    id: 3,
    title: "Full Stack Developer",
    company: "Tech Solutions",
    location: "Hyderabad",
    salary: "8 LPA",
  },
];

function Home() {
  return (
    <div>
      <h1>Job Portal</h1>

      {jobs.map((job) => (
        <div
          key={job.id}
          style={{
            border: "1px solid #ccc",
            padding: "15px",
            margin: "10px",
            borderRadius: "8px",
          }}
        >
          <h3>{job.title}</h3>
          <p>{job.company}</p>

          <Link to={`/job/${job.id}`}>
            <button>View Details</button>
          </Link>
        </div>
      ))}
    </div>
  );
}

function JobDetails() {
  const { id } = useParams();

  const job = jobs.find((job) => job.id === Number(id));

  return (
    <div>
      <h2>{job.title}</h2>

      <p>
        <strong>Company:</strong> {job.company}
      </p>

      <p>
        <strong>Location:</strong> {job.location}
      </p>

      <p>
        <strong>Salary:</strong> {job.salary}
      </p>

      <Link to="/apply">
        <button>Apply Now</button>
      </Link>
    </div>
  );
}

function ApplyForm() {
  const [name, setName] = useState("");

  const handleSubmit = (e) => {
    e.preventDefault();
    alert("Application Submitted Successfully");
  };

  return (
    <div>
      <h2>Apply Job</h2>

      <form onSubmit={handleSubmit}>
        <input
          type="text"
          placeholder="Enter Your Name"
          value={name}
          onChange={(e) => setName(e.target.value)}
          required
        />

        <br />
        <br />

        <button type="submit">Submit</button>
      </form>
    </div>
  );
}

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/job/:id" element={<JobDetails />} />
        <Route path="/apply" element={<ApplyForm />} />
      </Routes>
    </BrowserRouter>
  );
}

export default App;
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App";

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
