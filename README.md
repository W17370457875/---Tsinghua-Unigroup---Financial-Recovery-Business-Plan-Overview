
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tsinghua Unigroup Financial Recovery Business Plan</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background-color: #FFFFFF;
        }
        .card {
            background-color: white;
            border: 1px solid #E5E7EB;
            border-radius: 1.25rem; /* 20px */
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
            transition: all 0.3s cubic-bezier(0.25, 0.8, 0.25, 1);
            overflow: hidden;
            position: relative;
        }
        .highlight-gradient-blue {
            background: linear-gradient(135deg, rgba(59, 130, 246, 0), rgba(59, 130, 246, 0.05));
        }
        .highlight-gradient-purple {
            background: linear-gradient(135deg, rgba(139, 92, 246, 0), rgba(139, 92, 246, 0.05));
        }
        .highlight-gradient-amber {
            background: linear-gradient(135deg, rgba(245, 158, 11, 0), rgba(245, 158, 11, 0.05));
        }
        .highlight-gradient-red {
            background: linear-gradient(135deg, rgba(239, 68, 68, 0), rgba(239, 68, 68, 0.05));
        }
        .highlight-gradient-green {
            background: linear-gradient(135deg, rgba(34, 197, 94, 0), rgba(34, 197, 94, 0.05));
        }
        .highlight-gradient-teal {
            background: linear-gradient(135deg, rgba(20, 184, 166, 0), rgba(20, 184, 166, 0.05));
        }
    </style>
</head>
<body class="bg-white">
    <div class="max-w-7xl mx-auto p-4 md:p-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-4 md:gap-6">
            
            <!-- Card 1: Title Card -->
            <div class="card md:col-span-4 p-8 flex flex-col justify-center items-center text-center relative">
                <div class="absolute top-0 left-0 w-full h-full highlight-gradient-blue"></div>
                <h1 class="text-4xl md:text-6xl font-bold text-gray-800 mb-4">Tsinghua Unigroup</h1>
                <h2 class="text-2xl md:text-3xl font-semibold text-gray-600 mb-6">Financial Recovery Business Plan</h2>
                <div class="flex flex-wrap justify-center gap-4 text-sm md:text-base">
                    <span class="bg-blue-100 text-blue-800 px-4 py-2 rounded-full">Bankruptcy Reorganization</span>
                    <span class="bg-purple-100 text-purple-800 px-4 py-2 rounded-full">Asset Restructuring</span>
                    <span class="bg-amber-100 text-amber-800 px-4 py-2 rounded-full">Debt Resolution</span>
                    <span class="bg-green-100 text-green-800 px-4 py-2 rounded-full">3-5 Year Strategy</span>
                </div>
            </div>

            <!-- Card 2: Executive Summary -->
            <div class="card md:col-span-2 md:row-span-2 p-8 flex flex-col justify-between relative">
                <div class="absolute top-0 left-0 w-full h-full highlight-gradient-purple"></div>
                <div>
                    <h3 class="text-2xl font-bold text-gray-800 mb-4 flex items-center">
                        <i class="fa-solid fa-file-invoice-dollar text-purple-500 mr-3"></i>
                        Executive Summary
                    </h3>
                    <p class="text-gray-600 mb-4">Tsinghua Unigroup, a leading Chinese high-tech conglomerate, filed for bankruptcy reorganization in July 2021 after accumulating RMB 202.9 billion in total debt.</p>
                    <p class="text-gray-600 mb-4">This plan proposes a comprehensive 3-5 year financial recovery strategy focusing on asset restructuring, debt resolution, and business model transformation.</p>
                </div>
                <div class="mt-6">
                    <h4 class="text-lg font-semibold text-gray-700 mb-3">Key Strategy Pillars</h4>
                    <ul class="space-y-2">
                        <li class="flex items-start">
                            <i class="fa-solid fa-circle-check text-purple-500 mt-1 mr-2"></i>
                            <span class="text-gray-600">Asset sales and strategic partnerships</span>
                        </li>
                        <li class="flex items-start">
                            <i class="fa-solid fa-circle-check text-purple-500 mt-1 mr-2"></i>
                            <span class="text-gray-600">Debt restructuring and creditor negotiations</span>
                        </li>
                        <li class="flex items-start">
                            <i class="fa-solid fa-circle-check text-purple-500 mt-1 mr-2"></i>
                            <span class="text-gray-600">Operational improvements and cost reduction</span>
                        </li>
                        <li class="flex items-start">
                            <i class="fa-solid fa-circle-check text-purple-500 mt-1 mr-2"></i>
                            <span class="text-gray-600">Government support and bailout applications</span>
                        </li>
                    </ul>
                </div>
            </div>

            <!-- Card 3: Total Debt -->
            <div class="card md:col-span-2 p-8 flex flex-col justify-center items-center text-center relative">
                <div class="absolute top-0 left-0 w-full h-full highlight-gradient-red"></div>
                <div class="text-6xl md:text-8xl font-bold text-red-500 mb-2">202.9</div>
                <div class="text-xl md:text-2xl font-semibold text-gray-700 mb-1">RMB Billion</div>
                <div class="text-gray-500">Total Debt at Bankruptcy Filing</div>
                <div class="mt-4 w-full h-1 bg-gray-200 rounded-full overflow-hidden">
                    <div class="h-full bg-red-500 rounded-full" style="width: 85%"></div>
                </div>
                <div class="text-xs text-gray-500 mt-2">85% of Total Assets</div>
            </div>

            <!-- Card 4: Root Cause -->
            <div class="card md:col-span-2 p-8 flex flex-col justify-center relative">
                <div class="absolute top-0 left-0 w-full h-full highlight-gradient-amber"></div>
                <h3 class="text-xl font-bold text-gray-800 mb-3 flex items-center">
                    <i class="fa-solid fa-lightbulb text-amber-500 mr-3"></i>
                    Primary Cause of Collapse
                </h3>
                <div class="text-3xl font-bold text-amber-600 mb-2">"Short-term Borrowing for Long-term Investment"</div>
                <p class="text-gray-600">This strategy created a severe maturity mismatch, with 52% of total debt being short-term while investments had 5-10 year payback periods.</p>
                <div class="mt-4 flex items-center text-amber-700">
                    <i class="fa-solid fa-arrow-right-long mr-2"></i>
                    <span>Severe liquidity crisis</span>
                </div>
            </div>

            <!-- Card 5: Asset-Liability Ratio -->
            <div class="card md:col-span-2 p-8 flex flex-col relative">
                <div class="absolute top-0 left-0 w-full h-full highlight-gradient-blue"></div>
                <h3 class="text-xl font-bold text-gray-800 mb-4 flex items-center">
                    <i class="fa-solid fa-chart-pie text-blue-500 mr-3"></i>
                    Asset-Liability Ratio Trend
                </h3>
                <div class="flex-grow h-64">
                    <canvas id="assetLiabilityChart"></canvas>
                </div>
            </div>

            <!-- Card 6: Revenue vs Profit -->
            <div class="card md:col-span-2 p-8 flex flex-col relative">
                <div class="absolute top-0 left-0 w-full h-full highlight-gradient-teal"></div>
                <h3 class="text-xl font-bold text-gray-800 mb-4 flex items-center">
                    <i class="fa-solid fa-chart-line text-teal-500 mr-3"></i>
                    Revenue vs. Profitability
                </h3>
                <div class="flex-grow h-64">
                    <canvas id="revenueProfitChart"></canvas>
                </div>
            </div>

            <!-- Card 7: Key Financial Indicators -->
            <div class="card md:col-span-4 p-8 relative">
                <div class="absolute top-0 left-0 w-full h-full highlight-gradient-green"></div>
                <h3 class="text-2xl font-bold text-gray-800 mb-6 flex items-center">
                    <i class="fa-solid fa-chart-simple text-green-500 mr-3"></i>
                    Key Financial Indicators (2020H1)
                </h3>
                <div class="grid grid-cols-1 md:grid-cols-4 gap-6">
                    <div class="text-center">
                        <div class="text-4xl font-bold text-gray-700 mb-1">296.6</div>
                        <div class="text-sm text-gray-500">Total Assets (RMB B)</div>
                    </div>
                    <div class="text-center">
                        <div class="text-4xl font-bold text-red-500 mb-1">202.9</div>
                        <div class="text-sm text-gray-500">Total Liabilities (RMB B)</div>
                    </div>
                    <div class="text-center">
                        <div class="text-4xl font-bold text-amber-500 mb-1">68.4%</div>
                        <div class="text-sm text-gray-500">Asset-Liability Ratio</div>
                    </div>
                    <div class="text-center">
                        <div class="text-4xl font-bold text-red-500 mb-1">-13.8%</div>
                        <div class="text-sm text-gray-500">Net Profit Margin</div>
                    </div>
                </div>
            </div>

            <!-- Card 8: Factors Leading to Bankruptcy -->
            <div class="card md:col-span-2 md:row-span-2 p-8 flex flex-col relative">
                <div class="absolute top-0 left-0 w-full h-full highlight-gradient-red"></div>
                <h3 class="text-2xl font-bold text-gray-800 mb-6 flex items-center">
                    <i class="fa-solid fa-exclamation-triangle text-red-500 mr-3"></i>
                    Factors Leading to Bankruptcy
                </h3>
                <div class="space-y-4">
                    <div class="bg-red-50 p-4 rounded-lg">
                        <h4 class="font-semibold text-red-800 mb-2">Strategic Factors</h4>
                        <ul class="text-sm text-red-700 space-y-1">
                            <li>• Excessive & misguided expansion</li>
                            <li>• Over 60 acquisitions in 6 years</li>
                            <li>• Investment in unrelated businesses</li>
                        </ul>
                    </div>
                    <div class="bg-red-50 p-4 rounded-lg">
                        <h4 class="font-semibold text-red-800 mb-2">Financial Factors</h4>
                        <ul class="text-sm text-red-700 space-y-1">
                            <li>• Unsustainable debt accumulation</li>
                            <li>• 44x debt increase in 8 years</li>
                            <li>• Weak profitability and cash generation</li>
                        </ul>
                    </div>
                    <div class="bg-red-50 p-4 rounded-lg">
                        <h4 class="font-semibold text-red-800 mb-2">Management Issues</h4>
                        <ul class="text-sm text-red-700 space-y-1">
                            <li>• Concentration of power</li>
                            <li>• Lack of oversight</li>
                            <li>• Criminal activities and corruption</li>
                        </ul>
                    </div>
                </div>
            </div>

            <!-- Card 9: Corruption Details -->
            <div class="card md:col-span-2 p-8 flex flex-col relative">
                <div class="absolute top-0 left-0 w-full h-full highlight-gradient-amber"></div>
                <h3 class="text-xl font-bold text-gray-800 mb-4 flex items-center">
                    <i class="fa-solid fa-gavel text-amber-500 mr-3"></i>
                    Corruption Findings
                </h3>
                <div class="space-y-3">
                    <div class="flex justify-between items-center p-3 bg-amber-50 rounded-lg">
                        <span class="text-gray-700">Illegal possession of state assets</span>
                        <span class="font-bold text-amber-600">RMB 470M</span>
                    </div>
                    <div class="flex justify-between items-center p-3 bg-amber-50 rounded-lg">
                        <span class="text-gray-700">Causing national economic losses</span>
                        <span class="font-bold text-amber-600">RMB 890M</span>
                    </div>
                    <div class="flex justify-between items-center p-3 bg-amber-50 rounded-lg">
                        <span class="text-gray-700">Causing listed company losses</span>
                        <span class="font-bold text-amber-600">RMB 46.45M</span>
                    </div>
                </div>
                <div class="mt-4 p-3 bg-gray-100 rounded-lg">
                    <p class="text-sm text-gray-600">Zhao Weiguo was sentenced to <span class="font-semibold">death with a two-year reprieve</span> in May 2025 for these crimes.</p>
                </div>
            </div>

            <!-- Card 10: Timeline of Collapse -->
            <div class="card md:col-span-2 p-8 flex flex-col relative">
                <div class="absolute top-0 left-0 w-full h-full highlight-gradient-blue"></div>
                <h3 class="text-xl font-bold text-gray-800 mb-4 flex items-center">
                    <i class="fa-solid fa-timeline text-blue-500 mr-3"></i>
                    Timeline of Collapse
                </h3>
                <div class="space-y-3 text-sm">
                    <div class="flex items-start">
                        <div class="bg-blue-100 text-blue-800 px-2 py-1 rounded text-xs font-semibold mr-3 mt-1">2020-11</div>
                        <div class="text-gray-600">Failed to redeem RMB 1.3B bond, triggering debt crisis</div>
                    </div>
                    <div class="flex items-start">
                        <div class="bg-blue-100 text-blue-800 px-2 py-1 rounded text-xs font-semibold mr-3 mt-1">2021-07</div>
                        <div class="text-gray-600">Creditors filed bankruptcy reorganization application</div>
                    </div>
                    <div class="flex items-start">
                        <div class="bg-blue-100 text-blue-800 px-2 py-1 rounded text-xs font-semibold mr-3 mt-1">2021-12</div>
                        <div class="text-gray-600">Creditors approved reorganization plan with 95-100% recovery rate</div>
                    </div>
                    <div class="flex items-start">
                        <div class="bg-blue-100 text-blue-800 px-2 py-1 rounded text-xs font-semibold mr-3 mt-1">2022-07</div>
                        <div class="text-gray-600">Reorganization completed with new ownership structure</div>
                    </div>
                </div>
            </div>

            <!-- Card 11: Emergency Plan Overview -->
            <div class="card md:col-span-4 p-8 relative">
                <div class="absolute top-0 left-0 w-full h-full highlight-gradient-green"></div>
                <h3 class="text-2xl font-bold text-gray-800 mb-6 flex items-center">
                    <i class="fa-solid fa-helmet-safety text-green-500 mr-3"></i>
                    Emergency Plan for Overcoming Insolvency
                </h3>
                <div class="grid grid-cols-1 md:grid-cols-5 gap-4">
                    <div class="bg-green-50 p-4 rounded-lg text-center">
                        <div class="text-2xl font-bold text-green-600 mb-2">Event 1</div>
                        <div class="text-sm text-green-800">Immediate Asset Liquidation</div>
                    </div>
                    <div class="bg-green-50 p-4 rounded-lg text-center">
                        <div class="text-2xl font-bold text-green-600 mb-2">Event 2</div>
                        <div class="text-sm text-green-800">Debt Restructuring</div>
                    </div>
                    <div class="bg-green-50 p-4 rounded-lg text-center">
                        <div class="text-2xl font-bold text-green-600 mb-2">Event 3</div>
                        <div class="text-sm text-green-800">Strategic Asset Sale</div>
                    </div>
                    <div class="bg-green-50 p-4 rounded-lg text-center">
                        <div class="text-2xl font-bold text-green-600 mb-2">Event 4</div>
                        <div class="text-sm text-green-800">Government Support</div>
                    </div>
                    <div class="bg-green-50 p-4 rounded-lg text-center">
                        <div class="text-2xl font-bold text-green-600 mb-2">Event 5</div>
                        <div class="text-sm text-green-800">Cost Reduction</div>
                    </div>
                </div>
            </div>

            <!-- Card 12: Emergency Event 1 - Asset Liquidation -->
            <div class="card md:col-span-2 p-8 flex flex-col relative">
                <div class="absolute top-0 left-0 w-full h-full highlight-gradient-blue"></div>
                <h3 class="text-xl font-bold text-gray-800 mb-4 flex items-center">
                    <i class="fa-solid fa-money-bill-wave text-blue-500 mr-3"></i>
                    Emergency Event 1: Asset Liquidation
                </h3>
                <div class="space-y-3">
                    <div class="flex justify-between items-center">
                        <span class="text-gray-600">Real Estate Properties</span>
                        <span class="font-semibold">RMB 1.2B</span>
                    </div>
                    <div class="flex justify-between items-center">
                        <span class="text-gray-600">Non-core Subsidiaries</span>
                        <span class="font-semibold">RMB 1.6B</span>
                    </div>
                    <div class="flex justify-between items-center">
                        <span class="text-gray-600">Financial Investments</span>
                        <span class="font-semibold">RMB 0.64B</span>
                    </div>
                    <div class="flex justify-between items-center">
                        <span class="text-gray-600">Equipment & Inventory</span>
                        <span class="font-semibold">RMB 0.16B</span>
                    </div>
                    <div class="border-t pt-3 flex justify-between items-center">
                        <span class="font-bold text-gray-800">Net Proceeds</span>
                        <span class="font-bold text-blue-600">RMB 3.38B</span>
                    </div>
                </div>
            </div>

            <!-- Card 13: Emergency Event 2 - Debt Restructuring -->
            <div class="card md:col-span-2 p-8 flex flex-col relative">
                <div class="absolute top-0 left-0 w-full h-full highlight-gradient-purple"></div>
                <h3 class="text-xl font-bold text-gray-800 mb-4 flex items-center">
                    <i class="fa-solid fa-handshake-angle text-purple-500 mr-3"></i>
                    Emergency Event 2: Debt Restructuring
                </h3>
                <div class="space-y-3">
                    <div class="bg-purple-50 p-3 rounded-lg">
                        <div class="font-semibold text-purple-800 mb-1">Bank Loans (RMB 80B)</div>
                        <div class="text-sm text-purple-700">50% conversion to equity, 5-year extension, 4% interest</div>
                    </div>
                    <div class="bg-purple-50 p-3 rounded-lg">
                        <div class="font-semibold text-purple-800 mb-1">Corporate Bonds (RMB 50B)</div>
                        <div class="text-sm text-purple-700">New 10-year bonds, 20% haircut, 3% interest</div>
                    </div>
                    <div class="bg-purple-50 p-3 rounded-lg">
                        <div class="font-semibold text-purple-800 mb-1">Trade Creditors (RMB 30B)</div>
                        <div class="text-sm text-purple-700">30% immediate cash, 70% deferred over 3 years</div>
                    </div>
                    <div class="border-t pt-3">
                        <div class="font-bold text-gray-800">Total Debt Reduction</div>
                        <div class="font-bold text-purple-600">RMB 61.2B</div>
                    </div>
                </div>
            </div>

            <!-- Card 14: Emergency Event 3 - Strategic Asset Sale -->
            <div class="card md:col-span-2 p-8 flex flex-col relative">
                <div class="absolute top-0 left-0 w-full h-full highlight-gradient-amber"></div>
                <h3 class="text-xl font-bold text-gray-800 mb-4 flex items-center">
                    <i class="fa-solid fa-sellcast text-amber-500 mr-3"></i>
                    Emergency Event 3: Strategic Asset Sale
                </h3>
                <div class="space-y-3">
                    <div class="flex justify-between items-center">
                        <span class="text-gray-600">Real Estate Division</span>
                        <span class="font-semibold">RMB 8B</span>
                    </div>
                    <div class="flex justify-between items-center">
                        <span class="text-gray-600">Financial Services</span>
                        <span class="font-semibold">RMB 6B</span>
                    </div>
                    <div class="flex justify-between items-center">
                        <span class="text-gray-600">Consumer Electronics</span>
                        <span class="font-semibold">RMB 5B</span>
                    </div>
                    <div class="flex justify-between items-center">
                        <span class="text-gray-600">Energy Infrastructure</span>
                        <span class="font-semibold">RMB 4B</span>
                    </div>
                    <div class="border-t pt-3 flex justify-between items-center">
                        <span class="font-bold text-gray-800">Net Proceeds</span>
                        <span class="font-bold text-amber-600">RMB 17.89B</span>
                    </div>
                </div>
            </div>

            <!-- Card 15: Emergency Event 4 - Government Support -->
            <div class="card md:col-span-2 p-8 flex flex-col relative">
                <div class="absolute top-0 left-0 w-full h-full highlight-gradient-green"></div>
                <h3 class="text-xl font-bold text-gray-800 mb-4 flex items-center">
                    <i class="fa-solid fa-landmark text-green-500 mr-3"></i>
                    Emergency Event 4: Government Support
                </h3>
                <div class="space-y-3">
                    <div class="flex justify-between items-center">
                        <span class="text-gray-600">State-owned Asset Investment Fund</span>
                        <span class="font-semibold">RMB 50B</span>
                    </div>
                    <div class="flex justify-between items-center">
                        <span class="text-gray-600">MIIT Support</span>
                        <span class="font-semibold">RMB 15B</span>
                    </div>
                    <div class="flex justify-between items-center">
                        <span class="text-gray-600">Local Government Support</span>
                        <span class="font-semibold">RMB 20B</span>
                    </div>
                    <div class="flex justify-between items-center">
                        <span class="text-gray-600">Bank Consortium</span>
                        <span class="font-semibold">RMB 50B</span>
                    </div>
                    <div class="border-t pt-3 flex justify-between items-center">
                        <span class="font-bold text-gray-800">Total Government Support</span>
                        <span class="font-bold text-green-600">RMB 135B</span>
                    </div>
                </div>
            </div>

        </div>
    </div>
</body>
<script>
    // Asset-Liability Ratio Chart
    const assetLiabilityCtx = document.getElementById('assetLiabilityChart').getContext('2d');
    new Chart(assetLiabilityCtx, {
        type: 'line',
        data: {
            labels: ['2017', '2018', '2019', '2020H1'],
            datasets: [{
                label: 'Asset-Liability Ratio (%)',
                data: [62.09, 73.42, 73.46, 68.41],
                borderColor: '#3B82F6',
                backgroundColor: 'rgba(59, 130, 246, 0.1)',
                borderWidth: 2,
                fill: true,
                tension: 0.3
            }]
        },
        options: {
            responsive: true,
            maintainAspectRatio: false,
            plugins: {
                legend: {
                    display: false
                }
            },
            scales: {
                y: {
                    beginAtZero: false,
                    min: 60,
                    max: 80,
                    ticks: {
                        callback: function(value) {
                            return value + '%';
                        }
                    }
                }
            }
        }
    });

    // Revenue vs Profit Chart
    const revenueProfitCtx = document.getElementById('revenueProfitChart').getContext('2d');
    new Chart(revenueProfitCtx, {
        type: 'bar',
        data: {
            labels: ['2017', '2018', '2019', '2020H1'],
            datasets: [
                {
                    label: 'Operating Revenue (RMB B)',
                    data: [39.07, 48.30, 76.66, 32.80],
                    backgroundColor: 'rgba(20, 184, 166, 0.7)',
                    borderColor: '#14B8A6',
                    borderWidth: 1,
                    yAxisID: 'y'
                },
                {
                    label: 'Net Profit (RMB B)',
                    data: [1.06, -0.63, 1.43, -4.54],
                    backgroundColor: 'rgba(239, 68, 68, 0.7)',
                    borderColor: '#EF4444',
                    borderWidth: 1,
                    yAxisID: 'y1'
                }
            ]
        },
        options: {
            responsive: true,
            maintainAspectRatio: false,
            plugins: {
                legend: {
                    position: 'top',
                    labels: {
                        boxWidth: 12,
                        usePointStyle: true,
                        pointStyle: 'circle'
                    }
                }
            },
            scales: {
                y: {
                    type: 'linear',
                    display: true,
                    position: 'left',
                    title: {
                        display: true,
                        text: 'Revenue (RMB B)'
                    },
                    grid: {
                        drawOnChartArea: false
                    }
                },
                y1: {
                    type: 'linear',
                    display: true,
                    position: 'right',
                    title: {
                        display: true,
                        text: 'Net Profit (RMB B)'
                    },
                    grid: {
                        drawOnChartArea: true
                    }
                }
            }
        }
    });
</script>
</html>
