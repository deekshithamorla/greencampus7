<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Green Campus | Smart Sustainability</title>
    <link rel="stylesheet" href="style.css">
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700;800&display=swap" rel="stylesheet">
</head>
<body>

<!-- NAVBAR -->
<header class="navbar">
    <a href="#" class="logo">
        <span class="logo-icon">🌿</span>
        Green<span>Campus</span>
    </a>

    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#report">Report Issue</a>
        <a href="#dashboard">Dashboard</a>
        <a href="#suggestions">Suggestions</a>
    </nav>

    <button class="login-btn" onclick="openLogin()">Login / Register</button>
</header>

<!-- HERO SECTION -->
<section class="hero" id="home">
    <div class="hero-content">
        <span class="tag">🌍 BUILD A GREENER TOMORROW</span>
        <h1>Make Your Campus<br>
            <span>Greener & Cleaner</span>
        </h1>
        <p>
            Together, let's create a sustainable campus.
            Report environmental issues, track solutions
            and make a positive impact on our environment.
        </p>

        <div class="hero-buttons">
            <a href="#report" class="primary-btn">Report an Issue →</a>
            <a href="#about" class="secondary-btn">Explore More</a>
        </div>

        <div class="hero-note">
            🌱 Small Actions Today, A Greener Future Tomorrow!
        </div>
    </div>
</section>

<!-- ABOUT -->
<section class="section" id="about">
    <div class="section-heading">
        <span>OUR MISSION</span>
        <h2>Building a Sustainable Campus</h2>
        <p>Let's protect nature through smart campus management.</p>
    </div>

    <div class="feature-grid">
        <div class="feature-card">
            <div class="feature-icon">💧</div>
            <h3>Water Conservation</h3>
            <p>Identify water leakages and reduce unnecessary water wastage.</p>
        </div>

        <div class="feature-card">
            <div class="feature-icon">⚡</div>
            <h3>Energy Saving</h3>
            <p>Monitor electricity wastage and encourage clean energy.</p>
        </div>

        <div class="feature-card">
            <div class="feature-icon">♻️</div>
            <h3>Waste Management</h3>
            <p>Promote recycling and responsible waste disposal.</p>
        </div>

        <div class="feature-card">
            <div class="feature-icon">🌳</div>
            <h3>Green Spaces</h3>
            <p>Maintain gardens and improve greenery around campus.</p>
        </div>
    </div>
</section>

<!-- REPORT FORM -->
<section class="section report-section" id="report">
    <div class="section-heading">
        <span>TAKE ACTION</span>
        <h2>Report an Environmental Issue</h2>
        <p>Help us identify and solve campus environmental problems.</p>
    </div>

    <div class="report-container">
        <div class="report-image">
            <h2>Your Report<br>Can Make a Difference!</h2>
            <p>Every small report brings us one step closer to a greener campus.</p>
            <div class="report-emoji">🌱🌍</div>
        </div>

        <form id="issueForm" class="issue-form">
            <h3>Submit Your Complaint</h3>

            <label>Your Name</label>
            <input type="text" id="studentName" placeholder="Enter your name" required>

            <label>Issue Category</label>
            <select id="category" required>
                <option value="">Select category</option>
                <option>Water Leakage</option>
                <option>Electricity Wastage</option>
                <option>Waste Management</option>
                <option>Green Space Maintenance</option>
                <option>Other Environmental Issue</option>
            </select>

            <label>Campus Location</label>
            <input type="text" id="location" placeholder="Example: Block A, Room 101" required>

            <label>Describe the Issue</label>
            <textarea id="description" placeholder="Describe the environmental issue..." required></textarea>

            <button type="submit" class="primary-btn submit-btn">Submit Report →</button>
            <p id="formMessage" class="form-message"></p>
        </form>
    </div>
</section>

<!-- DASHBOARD -->
<section class="section dashboard-section" id="dashboard">
    <div class="section-heading">
        <span>LIVE OVERVIEW</span>
        <h2>Campus Sustainability Dashboard</h2>
        <p>Monitor and manage environmental complaints.</p>
    </div>

    <div class="stats-grid">
        <div class="stat-card">
            <div class="stat-icon blue">📋</div>
            <h3 id="totalCount">0</h3>
            <p>Total Complaints</p>
        </div>

        <div class="stat-card">
            <div class="stat-icon orange">⏳</div>
            <h3 id="pendingCount">0</h3>
            <p>Pending Issues</p>
        </div>

        <div class="stat-card">
            <div class="stat-icon purple">🔄</div>
            <h3 id="progressCount">0</h3>
            <p>In Progress</p>
        </div>

        <div class="stat-card">
            <div class="stat-icon green">✅</div>
            <h3 id="resolvedCount">0</h3>
            <p>Resolved Issues</p>
        </div>
    </div>

    <!-- SEARCH AND FILTER -->
    <div class="filter-box">
        <h3>Manage Environmental Reports</h3>

        <div class="filter-controls">
            <input type="search" id="searchInput" placeholder="🔍 Search by location or issue...">

            <select id="filterCategory">
                <option value="">All Categories</option>
                <option>Water Leakage</option>
                <option>Electricity Wastage</option>
                <option>Waste Management</option>
                <option>Green Space Maintenance</option>
                <option>Other Environmental Issue</option>
            </select>

            <select id="filterStatus">
                <option value="">All Status</option>
                <option>Pending</option>
                <option>In Progress</option>
                <option>Resolved</option>
            </select>
        </div>

        <div class="table-wrapper">
            <table>
                <thead>
                    <tr>
                        <th>Name</th>
                        <th>Category</th>
                        <th>Location</th>
                        <th>Description</th>
                        <th>Status</th>
                        <th>Action</th>
                    </tr>
                </thead>
                <tbody id="issueTable">
                </tbody>
            </table>
        </div>

        <p id="emptyMessage">No complaints reported yet.</p>
    </div>

    <!-- CATEGORY ANALYTICS -->
    <div class="analytics-box">
        <h3>📊 Category-wise Statistics</h3>
        <p>Number of complaints in each category</p>
        <div id="categoryChart" class="chart"></div>
    </div>
</section>

<!-- SUGGESTIONS -->
<section class="section suggestions-section" id="suggestions">
    <div class="section-heading">
        <span>GO GREEN</span>
        <h2>Smart Sustainability Suggestions</h2>
        <p>Simple habits can make a big environmental difference.</p>
    </div>

    <div class="suggestion-grid">
        <div class="suggestion-card water-card">
            <div class="suggestion-icon">💧</div>
            <h3>Save Water</h3>
            <ul>
                <li>Close taps after use.</li>
                <li>Report leaking water pipes.</li>
                <li>Use water responsibly.</li>
            </ul>
        </div>

        <div class="suggestion-card energy-card">
            <div class="suggestion-icon">⚡</div>
            <h3>Save Electricity</h3>
            <ul>
                <li>Switch off unused lights.</li>
                <li>Turn off fans in empty rooms.</li>
                <li>Use energy-efficient appliances.</li>
            </ul>
        </div>

        <div class="suggestion-card waste-card">
            <div class="suggestion-icon">♻️</div>
            <h3>Reduce Waste</h3>
            <ul>
                <li>Separate wet and dry waste.</li>
                <li>Use reusable materials.</li>
                <li>Recycle whenever possible.</li>
            </ul>
        </div>

        <div class="suggestion-card nature-card">
            <div class="suggestion-icon">🌳</div>
            <h3>Protect Nature</h3>
            <ul>
                <li>Plant more trees.</li>
                <li>Maintain campus gardens.</li>
                <li>Avoid plastic pollution.</li>
            </ul>
        </div>
    </div>
</section>

<!-- SDG SECTION -->
<section class="sdg-section">
    <div class="section-heading">
        <span>UNITED NATIONS</span>
        <h2>Supporting Sustainable Development Goals</h2>
    </div>

    <div class="sdg-grid">
        <div class="sdg-card">💧<h3>SDG 6</h3><p>Clean Water</p></div>
        <div class="sdg-card">⚡<h3>SDG 7</h3><p>Clean Energy</p></div>
        <div class="sdg-card">🏙️<h3>SDG 11</h3><p>Sustainable Cities</p></div>
        <div class="sdg-card">♻️<h3>SDG 12</h3><p>Responsible Consumption</p></div>
        <div class="sdg-card">🌍<h3>SDG 13</h3><p>Climate Action</p></div>
    </div>
</section>

<!-- FOOTER -->
<footer>
    <h2>🌿 Green Campus</h2>
    <p>Building a Cleaner and Greener Future</p>
    <p class="copyright">© 2026 Green Campus | Smart Sustainability Management System</p>
</footer>

<!-- LOGIN MODAL -->
<div id="loginModal" class="modal">
    <div class="modal-content">
        <button class="close-btn" onclick="closeLogin()">×</button>
        <h2>Welcome to Green Campus 🌿</h2>
        <p>Enter your details to continue.</p>

        <form id="loginForm">
            <label>Your Name</label>
            <input type="text" id="loginName" placeholder="Enter your name" required>

            <label>Role</label>
            <select id="loginRole">
                <option>Student</option>
                <option>Faculty</option>
                <option>Administrator</option>
            </select>

            <button class="primary-btn submit-btn" type="submit">Continue</button>
        </form>
        <p id="loginMessage"></p>
    </div>
</div>

<script src="script.js"></script>
</body>
</html>
