<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SmartSpend AI - 4-Year Academic Finance Predictor</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 50%, #f093fb 100%);
            min-height: 100vh;
            color: #333;
            position: relative;
        }

        .neural-network {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: -1;
            opacity: 0.1;
        }

        .container {
            max-width: 1600px;
            margin: 0 auto;
            padding: 20px;
        }

        .header {
            text-align: center;
            margin-bottom: 40px;
            color: white;
        }

        .header h1 {
            font-size: 3.5rem;
            margin-bottom: 10px;
            background: linear-gradient(45deg, #fff, #e0e6ff, #ffd700);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            text-shadow: 0 0 30px rgba(255,255,255,0.5);
            animation: rainbow 3s ease-in-out infinite alternate;
        }

        @keyframes rainbow {
            0% { filter: hue-rotate(0deg); }
            100% { filter: hue-rotate(360deg); }
        }

        .ai-badge {
            display: inline-flex;
            align-items: center;
            background: rgba(255,255,255,0.15);
            padding: 10px 20px;
            border-radius: 25px;
            margin-top: 15px;
            backdrop-filter: blur(15px);
            border: 2px solid rgba(255,255,255,0.3);
            animation: glow 2s ease-in-out infinite alternate;
        }

        @keyframes glow {
            from { box-shadow: 0 0 20px rgba(255,255,255,0.3); }
            to { box-shadow: 0 0 40px rgba(255,255,255,0.6); }
        }

        /* Student Info Card Styles */
        .student-info-section {
            margin-bottom: 30px;
        }

        .student-info-card {
            background: rgba(255, 255, 255, 0.95);
            border-radius: 20px;
            padding: 30px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(255,255,255,0.2);
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            position: relative;
            overflow: hidden;
        }

        .student-info-card::after {
            content: '';
            position: absolute;
            top: -50%;
            right: -50%;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, transparent 70%);
            animation: shimmer 4s ease-in-out infinite;
        }

        @keyframes shimmer {
            0%, 100% { transform: rotate(0deg); }
            50% { transform: rotate(180deg); }
        }

        .student-info-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 30px 60px rgba(0,0,0,0.15);
        }

        .student-info-header {
            display: flex;
            align-items: center;
            margin-bottom: 30px;
            padding-bottom: 20px;
            border-bottom: 2px solid rgba(102, 126, 234, 0.2);
            position: relative;
            z-index: 1;
        }

        .student-avatar {
            width: 80px;
            height: 80px;
            border-radius: 50%;
            background: linear-gradient(135deg, #667eea, #764ba2);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2.5rem;
            color: white;
            margin-right: 20px;
            animation: pulse 2s ease-in-out infinite;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }

        .student-basic-info h2 {
            color: #667eea;
            font-size: 1.8rem;
            margin-bottom: 5px;
        }

        .student-basic-info .student-id {
            color: #666;
            font-size: 1.1rem;
            font-weight: 500;
        }

        .student-basic-info .student-course {
            color: #764ba2;
            font-size: 1rem;
            margin-top: 5px;
            font-weight: 600;
        }

        .student-details-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
            position: relative;
            z-index: 1;
        }

        .detail-section {
            background: rgba(240, 248, 255, 0.8);
            padding: 20px;
            border-radius: 15px;
            border-left: 4px solid #667eea;
            transition: all 0.3s ease;
        }

        .detail-section:hover {
            transform: translateX(5px);
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
        }

        .section-title {
            font-size: 1.2rem;
            font-weight: bold;
            color: #667eea;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .detail-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 12px 0;
            border-bottom: 1px solid rgba(0,0,0,0.05);
            transition: all 0.3s ease;
        }

        .detail-item:last-child {
            border-bottom: none;
        }

        .detail-item:hover {
            background: rgba(255,255,255,0.5);
            margin: 0 -10px;
            padding: 12px 10px;
            border-radius: 8px;
        }

        .detail-label {
            font-weight: 500;
            color: #555;
        }

        .detail-value {
            font-weight: bold;
            color: #333;
        }

        .amount-positive {
            color: #27ae60;
        }

        .amount-negative {
            color: #e74c3c;
        }

        .amount-neutral {
            color: #f39c12;
        }

        .status-badge {
            padding: 6px 12px;
            border-radius: 20px;
            font-size: 0.9rem;
            font-weight: bold;
            text-transform: uppercase;
        }

        .status-paid {
            background: #e8f5e8;
            color: #27ae60;
            border: 1px solid #27ae60;
        }

        .status-pending {
            background: #fff3cd;
            color: #f39c12;
            border: 1px solid #f39c12;
        }

        .status-overdue {
            background: #f8d7da;
            color: #e74c3c;
            border: 1px solid #e74c3c;
            animation: urgentPulse 2s ease-in-out infinite;
        }

        @keyframes urgentPulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }

        .due-date-highlight {
            background: linear-gradient(135deg, #ff6b6b, #ff8e8e);
            color: white;
            padding: 8px 15px;
            border-radius: 25px;
            font-weight: bold;
            animation: dateAlert 2s ease-in-out infinite alternate;
        }

        @keyframes dateAlert {
            from { box-shadow: 0 0 10px rgba(255, 107, 107, 0.5); }
            to { box-shadow: 0 0 20px rgba(255, 107, 107, 0.8); }
        }

        .main-dashboard {
            display: grid;
            grid-template-columns: 1fr 400px;
            gap: 30px;
            margin-bottom: 30px;
        }

        .year-selector {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-bottom: 30px;
        }

        .year-tab {
            background: rgba(255,255,255,0.9);
            padding: 15px 25px;
            border-radius: 15px;
            cursor: pointer;
            transition: all 0.3s ease;
            border: 2px solid transparent;
            font-weight: bold;
            position: relative;
            overflow: hidden;
        }

        .year-tab::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.6), transparent);
            transition: left 0.5s;
        }

        .year-tab:hover::before {
            left: 100%;
        }

        .year-tab.active {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            transform: scale(1.1);
            box-shadow: 0 10px 25px rgba(102, 126, 234, 0.4);
        }

        .year-tab:hover {
            transform: translateY(-5px);
        }

        .card {
            background: rgba(255, 255, 255, 0.95);
            border-radius: 20px;
            padding: 30px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(255,255,255,0.2);
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            position: relative;
            overflow: hidden;
        }

        .card::after {
            content: '';
            position: absolute;
            top: -50%;
            right: -50%;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, transparent 70%);
            animation: shimmer 4s ease-in-out infinite;
        }

        .card:hover {
            transform: translateY(-10px);
            box-shadow: 0 30px 60px rgba(0,0,0,0.15);
        }

        .prediction-table {
            width: 100%;
            border-collapse: collapse;
            margin: 20px 0;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
        }

        .prediction-table thead {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
        }

        .prediction-table th,
        .prediction-table td {
            padding: 15px;
            text-align: center;
            position: relative;
        }

        .prediction-table tbody tr {
            background: rgba(255,255,255,0.9);
            transition: all 0.3s ease;
        }

        .prediction-table tbody tr:nth-child(even) {
            background: rgba(240,248,255,0.9);
        }

        .prediction-table tbody tr:hover {
            background: rgba(102, 126, 234, 0.1);
            transform: scale(1.02);
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }

        .ai-insights-panel {
            background: linear-gradient(135deg, rgba(102, 126, 234, 0.1), rgba(118, 75, 162, 0.1));
            border: 2px solid rgba(102, 126, 234, 0.3);
            position: sticky;
            top: 20px;
            height: fit-content;
        }

        .insight-item {
            background: rgba(255,255,255,0.8);
            margin: 15px 0;
            padding: 20px;
            border-radius: 15px;
            border-left: 5px solid #667eea;
            transition: all 0.3s ease;
            cursor: pointer;
        }

        .insight-item:hover {
            transform: translateX(10px);
            box-shadow: 0 10px 20px rgba(0,0,0,0.1);
            background: rgba(255,255,255,1);
        }

        .floating-stats {
            position: fixed;
            bottom: 30px;
            right: 30px;
            background: rgba(255,255,255,0.95);
            padding: 20px;
            border-radius: 20px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.1);
            backdrop-filter: blur(15px);
            border: 2px solid rgba(102, 126, 234, 0.3);
            z-index: 1000;
            transition: all 0.3s ease;
        }

        .floating-stats:hover {
            transform: scale(1.05);
        }

        .floating-stats h4 {
            color: #667eea;
            margin-bottom: 10px;
        }

        .ai-loading {
            display: inline-block;
            width: 20px;
            height: 20px;
            border: 3px solid rgba(102, 126, 234, 0.3);
            border-radius: 50%;
            border-top-color: #667eea;
            animation: spin 1s ease-in-out infinite;
            margin-right: 10px;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }

        /* Responsive Design */
        @media (max-width: 1200px) {
            .main-dashboard {
                grid-template-columns: 1fr;
            }
            .student-details-grid {
                grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            }
        }

        @media (max-width: 768px) {
            .year-selector {
                flex-wrap: wrap;
                gap: 10px;
            }
            .student-info-header {
                flex-direction: column;
                text-align: center;
            }
            .student-avatar {
                margin-right: 0;
                margin-bottom: 15px;
            }
            .student-details-grid {
                grid-template-columns: 1fr;
            }
            .floating-stats {
                bottom: 20px;
                right: 20px;
                left: 20px;
            }
            .detail-item {
                flex-direction: column;
                align-items: flex-start;
                gap: 5px;
            }
        }

        @media (max-width: 480px) {
            .header h1 {
                font-size: 2.5rem;
            }
            .student-info-card {
                padding: 20px;
            }
            .detail-section {
                padding: 15px;
            }
        }
    </style>
</head>
<body>
    <canvas class="neural-network" id="neuralCanvas"></canvas>

    <div class="container">
        <!-- Header Section -->
        <div class="header">
            <h1>🎓 SmartSpend AI Pro</h1>
            <p>Revolutionary 4-Year Academic Finance Predictor & Life Planner</p>
            <div class="ai-badge">
                <div class="ai-loading"></div>
                Advanced ML Algorithms Active • Predictive Analysis Ready
            </div>
        </div>

        <!-- Student Information Card -->
        <div class="student-info-section">
            <div class="student-info-card">
                <!-- Student Header with Avatar and Basic Info -->
                <div class="student-info-header">
                    <div class="student-avatar">
                        🎓
                    </div>
                    <div class="student-basic-info">
                        <h2>Priya Sharma</h2>
                        <div class="student-id">Roll No: CS2024001</div>
                        <div class="student-course">Computer Science Engineering • 2nd Year</div>
                    </div>
                </div>

                <!-- Student Details Grid -->
                <div class="student-details-grid">
                    <!-- Fee Information Section -->
                    <div class="detail-section">
                        <div class="section-title">
                            💰 Fee Information
                        </div>
                        <div class="detail-item">
                            <span class="detail-label">Fees Paid</span>
                            <span class="detail-value amount-positive">₹85,000</span>
                        </div>
                        <div class="detail-item">
                            <span class="detail-label">Fees Due</span>
                            <span class="detail-value amount-negative">₹15,000</span>
                        </div>
                        <div class="detail-item">
                            <span class="detail-label">Transportation Fees</span>
                            <span class="detail-value amount-neutral">₹8,500</span>
                        </div>
                        <div class="detail-item">
                            <span class="detail-label">Lab Fees</span>
                            <span class="detail-value amount-positive">₹12,000 (Paid)</span>
                        </div>
                    </div>

                    <!-- Additional Charges Section -->
                    <div class="detail-section">
                        <div class="section-title">
                            🏠 Additional Charges
                        </div>
                        <div class="detail-item">
                            <span class="detail-label">Hostel Fees</span>
                            <span class="detail-value amount-positive">₹45,000 (Paid)</span>
                        </div>
                        <div class="detail-item">
                            <span class="detail-label">Scholarship/Concession</span>
                            <span class="detail-value amount-positive">-₹25,000</span>
                        </div>
                        <div class="detail-item">
                            <span class="detail-label">Other Charges</span>
                            <span class="detail-value amount-neutral">₹3,200</span>
                        </div>
                        <div class="detail-item">
                            <span class="detail-label">Library Fees</span>
                            <span class="detail-value amount-positive">₹2,500 (Paid)</span>
                        </div>
                    </div>

                    <!-- Payment Status Section -->
                    <div class="detail-section">
                        <div class="section-title">
                            📋 Payment Status
                        </div>
                        <div class="detail-item">
                            <span class="detail-label">Current Status</span>
                            <span class="detail-value">
                                <span class="status-badge status-pending">Partial Payment</span>
                            </span>
                        </div>
                        <div class="detail-item">
                            <span class="detail-label">Last Payment</span>
                            <span class="detail-value">₹50,000 - Jan 15, 2025</span>
                        </div>
                        <div class="detail-item">
                            <span class="detail-label">Payment Method</span>
                            <span class="detail-value">Online Transfer</span>
                        </div>
                        <div class="detail-item">
                            <span class="detail-label">Late Fee</span>
                            <span class="detail-value amount-negative">₹500</span>
                        </div>
                    </div>

                    <!-- Due Date and Actions Section -->
                    <div class="detail-section">
                        <div class="section-title">
                            ⏰ Important Dates
                        </div>
                        <div class="detail-item">
                            <span class="detail-label">Next Due Date</span>
                            <span class="detail-value">
                                <span class="due-date-highlight">March 15, 2025</span>
                            </span>
                        </div>
                        <div class="detail-item">
                            <span class="detail-label">Days Remaining</span>
                            <span class="detail-value amount-negative">18 days</span>
                        </div>
                        <div class="detail-item">
                            <span class="detail-label">Semester End</span>
                            <span class="detail-value">May 30, 2025</span>
                        </div>
                        <div class="detail-item">
                            <span class="detail-label">Registration Status</span>
                            <span class="detail-value">
                                <span class="status-badge status-paid">Active</span>
                            </span>
                        </div>
                    </div>
                </div>

                <!-- Quick Actions (Optional Enhancement) -->
                <div style="margin-top: 25px; text-align: center; padding-top: 20px; border-top: 2px solid rgba(102, 126, 234, 0.2);">
                    <button style="background: linear-gradient(135deg, #667eea, #764ba2); color: white; border: none; padding: 12px 25px; border-radius: 25px; cursor: pointer; font-weight: bold; margin: 0 10px; transition: all 0.3s ease;" onmouseover="this.style.transform='translateY(-3px)'" onmouseout="this.style.transform='translateY(0)'">
                        💳 Make Payment
                    </button>
                    <button style="background: rgba(255,255,255,0.9); color: #667eea; border: 2px solid #667eea; padding: 12px 25px; border-radius: 25px; cursor: pointer; font-weight: bold; margin: 0 10px; transition: all 0.3s ease;" onmouseover="this.style.transform='translateY(-3px)'; this.style.background='#667eea'; this.style.color='white'" onmouseout="this.style.transform='translateY(0)'; this.style.background='rgba(255,255,255,0.9)'; this.style.color='#667eea'">
                        📄 Download Receipt
                    </button>
                </div>
            </div>
        </div>

        <!-- Year Selection -->
        <div class="year-selector">
            <div class="year-tab active" onclick="switchYear(1)">
                <div style="font-size: 1.5rem;">🎯</div>
                1st Year<br><small>Foundation</small>
            </div>
            <div class="year-tab" onclick="switchYear(2)">
                <div style="font-size: 1.5rem;">📈</div>
                2nd Year<br><small>Growth</small>
            </div>
            <div class="year-tab" onclick="switchYear(3)">
                <div style="font-size: 1.5rem;">💼</div>
                3rd Year<br><small>Specialization</small>
            </div>
            <div class="year-tab" onclick="switchYear(4)">
                <div style="font-size: 1.5rem;">🚀</div>
                4th Year<br><small>Career Launch</small>
            </div>
        </div>

        <div class="main-dashboard">
            <!-- Main Prediction Table -->
            <div class="card">
                <h3 style="color: #667eea; margin-bottom: 20px; font-size: 1.5rem; position: relative; z-index: 1;">
                    📊 AI-Predicted Expenses for <span id="currentYear">2nd Year</span>
                </h3>
                
                <table class="prediction-table" id="expenseTable">
                    <thead>
                        <tr>
                            <th>Expense Category</th>
                            <th>Monthly Average</th>
                            <th>Semester Total</th>
                            <th>Annual Total</th>
                            <th>AI Confidence</th>
                        </tr>
                    </thead>
                    <tbody id="expenseTableBody">
                        <tr>
                            <td style="text-align: left;"><span style="font-size: 1.2rem;">🍕</span> Food & Dining</td>
                            <td>₹8,500</td>
                            <td>₹42,500</td>
                            <td>₹85,000</td>
                            <td style="color: #27ae60; font-weight: bold;">94%</td>
                        </tr>
                        <tr>
                            <td style="text-align: left;"><span style="font-size: 1.2rem;">📚</span> Books & Supplies</td>
                            <td>₹3,500</td>
                            <td>₹17,500</td>
                            <td>₹35,000</td>
                            <td style="color: #27ae60; font-weight: bold;">89%</td>
                        </tr>
                        <tr>
                            <td style="text-align: left;"><span style="font-size: 1.2rem;">🚗</span> Transportation</td>
                            <td>₹2,400</td>
                            <td>₹12,000</td>
                            <td>₹24,000</td>
                            <td style="color: #27ae60; font-weight: bold;">91%</td>
                        </tr>
                        <tr>
                            <td style="text-align: left;"><span style="font-size: 1.2rem;">🎬</span> Entertainment</td>
                            <td>₹3,200</td>
                            <td>₹16,000</td>
                            <td>₹32,000</td>
                            <td style="color: #f39c12; font-weight: bold;">86%</td>
                        </tr>
                        <tr>
                            <td style="text-align: left;"><span style="font-size: 1.2rem;">📱</span> Communication</td>
                            <td>₹1,000</td>
                            <td>₹5,000</td>
                            <td>₹10,000</td>
                            <td style="color: #27ae60; font-weight: bold;">95%</td>
                        </tr>
                    </tbody>
                </table>

                <div style="margin-top: 30px; padding: 20px; background: rgba(102, 126, 234, 0.1); border-radius: 15px; position: relative; z-index: 1;">
                    <h4 style="color: #667eea; margin-bottom: 15px;">📈 Year-over-Year Analysis</h4>
                    <p>Your spending pattern shows a 12% increase from 1st year, which is typical for 2nd year students. Focus on optimizing food and entertainment expenses for better savings.</p>
                </div>
            </div>

            <!-- AI Insights Panel -->
            <div class="card ai-insights-panel">
                <h3 style="color: #667eea; margin-bottom: 20px; position: relative; z-index: 1;">🧠 AI Financial Coach</h3>
                <div id="aiInsightsList">
                    <div class="insight-item">
                        <div style="font-size: 1.5rem; margin-bottom: 10px;">📈 Growth Phase</div>
                        <div>Your expenses naturally increase as you explore more opportunities and social activities.</div>
                    </div>
                    
                    <div class="insight-item">
                        <div style="font-size: 1.5rem; margin-bottom: 10px;">⚠️ Social Spending Alert</div>
                        <div>Second-year students spend 28% more on entertainment. Set weekly limits to stay on track.</div>
                    </div>
                    
                    <div class="insight-item">
                        <div style="font-size: 1.5rem; margin-bottom: 10px;">💰 Income Opportunity</div>
                        <div>Consider part-time tutoring - 2nd years earn average ₹8,000/month helping 1st years.</div>
                    </div>
                </div>

                <div style="margin-top: 30px; text-align: center;">
                    <button onclick="generatePersonalizedPlan()" style="background: linear-gradient(135deg, #667eea, #764ba2); color: white; border: none; padding: 15px 25px; border-radius: 25px; cursor: pointer; font-weight: bold; transition: all 0.3s ease;">
                        ✨ Generate Personal Finance Plan
                    </button>
                </div>
            </div>
        </div>
    </div>

    <div class="floating-stats">
        <h4>🎯 Current Analysis</h4>
        <div id="floatingStatsContent">
            <div>Prediction Accuracy: <strong>94.2%</strong></div>
            <div>Money Saved: <strong>₹58,500</strong></div>
            <div>Goals on Track: <strong>8/10</strong></div>
            <div>Fee Status: <strong style="color: #f39c12;">Pending</strong></div>
        </div>
    </div>

    <script>
        // Neural network background animation
        function createNeuralNetwork() {
            const canvas = document.getElementById('neuralCanvas');
            const ctx = canvas.getContext('2d');
        
            canvas.
        }
        
