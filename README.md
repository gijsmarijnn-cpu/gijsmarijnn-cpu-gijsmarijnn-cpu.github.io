# gijsmarijnn-cpu-gijsmarijnn-cpu.github.io
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Power Shifting Organizations Landscape</title>
    <script src="https://unpkg.com/react@18/umd/react.development.js"></script>
    <script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
    <script src="https://cdn.tailwindcss.com"></script>
</head>
<body>
    <div id="root"></div>
    
    <script type="text/babel">
        const { useState, useEffect } = React;
        
        const PowerShiftingMap = () => {
            const [organizations, setOrganizations] = useState([]);
            const [loading, setLoading] = useState(true);
            const [selectedOrg, setSelectedOrg] = useState(null);
            const [filter, setFilter] = useState('all');
            const [hoveredOrg, setHoveredOrg] = useState(null);

            useEffect(() => {
                loadData();
            }, []);

            const loadData = async () => {
                try {
                    // You'll need to replace this with your actual data
                    const sampleData = [
                        ["Organisations", "Org type", "Financial", "Decision-making", "Ideational", "Narrative"],
                        ["SIDA", "Donor", "x", "x", "x", "x"],
                        ["Gulf State Donors", "Donor", "x", "x", "x", null],
                        ["EU", "Donor", "x", "x", null, null],
                        ["ASEAN", "Donor", null, "x", "x", null],
                        ["RINGO Project", "Initiative (Global)", "x", "x", "x", "x"],
                        ["Pledge4Change", "Initiative (Global)", "x", "x", null, "x"],
                        ["Local2030", "Initiative (Global)", null, "x", null, null],
                        ["BUILD Programme", "Initiative (North-based)", "x", "x", "x", "x"],
                        ["Giving for Change", "Initiative (North-based)", "x", "x", "x", "x"]
                    ];

                    const processedOrgs = [];
                    
                    for (let i = 1; i < sampleData.length; i++) {
                        const row = sampleData[i];
                        if (!row || !row[0] || row[0] === "") continue;
                        
                        const org = {
                            id: i,
                            name: row[0],
                            type: row[1] || 'Unknown',
                            financial: row[2] === "x",
                            decisionMaking: row[3] === "x", 
                            ideational: row[4] === "x",
                            narrative: row[5] === "x"
                        };
                        
                        const powerTypes = [];
                        if (org.financial) powerTypes.push("Financial");
                        if (org.decisionMaking) powerTypes.push("Decision-making");
                        if (org.ideational) powerTypes.push("Ideational");
                        if (org.narrative) powerTypes.push("Narrative");
                        
                        org.powerTypes = powerTypes;
                        org.powerCount = powerTypes.length;
                        org.position = calculatePosition(org, i);
                        
                        processedOrgs.push(org);
                    }
                    
                    setOrganizations(processedOrgs);
                    setLoading(false);
                } catch (error) {
                    console.error('Error loading data:', error);
                    setLoading(false);
                }
            };

            const calculatePosition = (org, seed) => {
                const centerX = 400;
                const centerY = 300;
                const radius = 100;
                
                const positions = {
                    Financial: { x: centerX, y: centerY - radius * 1.2 },
                    'Decision-making': { x: centerX + radius * 1.2, y: centerY },
                    Ideational: { x: centerX, y: centerY + radius * 1.2 },
                    Narrative: { x: centerX - radius * 1.2, y: centerY }
                };
                
                const random1 = (seed * 9301 + 49297) % 233280 / 233280;
                const random2 = (seed * 1327 + 93217) % 233280 / 233280;
                
                if (org.powerCount === 0) {
                    return { 
                        x: centerX + (random1 - 0.5) * 30, 
                        y: centerY + (random2 - 0.5) * 30 
                    };
                }
                
                if (org.powerCount === 1) {
                    const powerType = org.powerTypes[0];
                    const basePos = positions[powerType];
                    const spread = 60;
                    return {
                        x: basePos.x + (random1 - 0.5) * spread,
                        y: basePos.y + (random2 - 0.5) * spread
                    };
                }
                
                let totalX = 0, totalY = 0;
                org.powerTypes.forEach(powerType => {
                    const pos = positions[powerType];
                    totalX += pos.x;
                    totalY += pos.y;
                });
                
                const avgX = totalX / org.powerCount;
                const avgY = totalY / org.powerCount;
                const spread = 40;
                
                return {
                    x: avgX + (random1 - 0.5) * spread,
                    y: avgY + (random2 - 0.5) * spread
                };
            };

            const getOrgColor = (org) => {
                const typeColors = {
                    'Donor': '#3B82F6',
                    'Initiative (Global)': '#10B981',
                    'Initiative (North-based)': '#F59E0B',
                    'Initiative (South-based)': '#EF4444',
                    'Network (Global)': '#8B5CF6',
                    'Network (North-based)': '#A855F7',
                    'Network (South-based)': '#7C3AED',
                    'NGO (Global)': '#06B6D4',
                    'NGO (North-based)': '#0891B2',
                    'NGO (South-based)': '#0E7490',
                    'Philanthropy (Global)': '#EC4899',
                    'Philanthropy (North-based)': '#DB2777',
                    'Philanthropy (South-based)': '#BE185D',
                    'Unknown': '#9CA3AF'
                };
                return typeColors[org.type] || '#9CA3AF';
            };

            const getOrgSize = (org) => {
                if (org.powerCount === 0) return 6;
                return Math.max(8, 6 + org.powerCount * 2);
            };

            const filteredOrgs = organizations.filter(org => {
                if (filter === 'all') return true;
                if (filter === 'multiple') return org.powerCount > 1;
                return org.powerTypes.includes(filter);
            });

            const stats = {
                total: organizations.length,
                financial: organizations.filter(o => o.financial).length,
                decisionMaking: organizations.filter(o => o.decisionMaking).length,
                ideational: organizations.filter(o => o.ideational).length,
                narrative: organizations.filter(o => o.narrative).length,
                multiple: organizations.filter(o => o.powerCount > 1).length
            };

            if (loading) {
                return React.createElement('div', { className: "flex items-center justify-center h-96" },
                    React.createElement('div', { className: "text-lg" }, "Loading organizations data...")
                );
            }

            return React.createElement('div', { className: "w-full min-h-screen bg-gradient-to-br from-gray-50 to-blue-50 p-4" },
                React.createElement('div', { className: "max-w-7xl mx-auto" },
                    React.createElement('div', { className: "text-center mb-6" },
                        React.createElement('h1', { className: "text-4xl font-bold text-gray-800 mb-2" },
                            "Power Shifting Organizations Landscape"
                        ),
                        React.createElement('p', { className: "text-lg text-gray-600" },
                            `Interactive map showing how ${stats.total} organizations focus their power shifting efforts`
                        )
                    ),
                    
                    // Stats Dashboard
                    React.createElement('div', { className: "bg-white rounded-xl p-6 mb-6 shadow-lg" },
                        React.createElement('div', { className: "grid grid-cols-2 md:grid-cols-6 gap-6" },
                            React.createElement('div', { className: "text-center" },
                                React.createElement('div', { className: "text-3xl font-bold text-gray-800" }, stats.total),
                                React.createElement('div', { className: "text-sm text-gray-600 font-medium" }, "Total Organizations")
                            ),
                            React.createElement('div', { className: "text-center" },
                                React.createElement('div', { className: "text-3xl font-bold text-blue-600" }, stats.financial),
                                React.createElement('div', { className: "text-sm text-gray-600 font-medium" }, "Financial Power")
                            ),
                            React.createElement('div', { className: "text-center" },
                                React.createElement('div', { className: "text-3xl font-bold text-green-600" }, stats.decisionMaking),
                                React.createElement('div', { className: "text-sm text-gray-600 font-medium" }, "Decision-making")
                            ),
                            React.createElement('div', { className: "text-center" },
                                React.createElement('div', { className: "text-3xl font-bold text-purple-600" }, stats.ideational),
                                React.createElement('div', { className: "text-sm text-gray-600 font-medium" }, "Ideational Power")
                            ),
                            React.createElement('div', { className: "text-center" },
                                React.createElement('div', { className: "text-3xl font-bold text-red-600" }, stats.narrative),
                                React.createElement('div', { className: "text-sm text-gray-600 font-medium" }, "Narrative Power")
                            ),
                            React.createElement('div', { className: "text-center" },
                                React.createElement('div', { className: "text-3xl font-bold text-indigo-600" }, stats.multiple),
                                React.createElement('div', { className: "text-sm text-gray-600 font-medium" }, "Multi-Power")
                            )
                        ),
                        
                        React.createElement('div', { className: "mt-4 flex justify-center" },
                            React.createElement('select', {
                                value: filter,
                                onChange: (e) => setFilter(e.target.value),
                                className: "px-4 py-2 border border-gray-300 rounded-lg bg-white shadow-sm focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                            },
                                React.createElement('option', { value: "all" }, `Show All Organizations (${stats.total})`),
                                React.createElement('option', { value: "Financial" }, `Financial Power Only (${stats.financial})`),
                                React.createElement('option', { value: "Decision-making" }, `Decision-making Only (${stats.decisionMaking})`),
                                React.createElement('option', { value: "Ideational" }, `Ideational Power Only (${stats.ideational})`),
                                React.createElement('option', { value: "Narrative" }, `Narrative Power Only (${stats.narrative})`),
                                React.createElement('option', { value: "multiple" }, `Multi-Power Organizations (${stats.multiple})`)
                            )
                        )
                    ),

                    // Main Visualization
                    React.createElement('div', { className: "bg-white rounded-xl shadow-lg overflow-hidden" },
                        React.createElement('div', { className: "p-4 bg-gray-50 border-b" },
                            React.createElement('h2', { className: "text-xl font-semibold text-gray-800" }, "Power Type Distribution Map"),
                            React.createElement('p', { className: "text-sm text-gray-600 mt-1" },
                                "Organizations positioned by power focus areas • Overlapping spheres show multi-power organizations"
                            )
                        ),
                        
                        React.createElement('div', { className: "relative" },
                            React.createElement('svg', { width: "800", height: "600", className: "w-full", viewBox: "0 0 800 600" },
                                // Background gradient
                                React.createElement('defs', {},
                                    React.createElement('radialGradient', { id: "bgGradient", cx: "50%", cy: "50%", r: "50%" },
                                        React.createElement('stop', { offset: "0%", stopColor: "#f8fafc" }),
                                        React.createElement('stop', { offset: "100%", stopColor: "#e2e8f0" })
                                    )
                                ),
                                React.createElement('rect', { width: "800", height: "600", fill: "url(#bgGradient)" }),
                                
                                // Power spheres
                                React.createElement('circle', { cx: "400", cy: "180", r: "120", fill: "rgba(59, 130, 246, 0.08)", stroke: "rgba(59, 130, 246, 0.4)", strokeWidth: "2", strokeDasharray: "5,5" }),
                                React.createElement('circle', { cx: "520", cy: "300", r: "120", fill: "rgba(16, 185, 129, 0.08)", stroke: "rgba(16, 185, 129, 0.4)", strokeWidth: "2", strokeDasharray: "5,5" }),
                                React.createElement('circle', { cx: "400", cy: "420", r: "120", fill: "rgba(139, 92, 246, 0.08)", stroke: "rgba(139, 92, 246, 0.4)", strokeWidth: "2", strokeDasharray: "5,5" }),
                                React.createElement('circle', { cx: "280", cy: "300", r: "120", fill: "rgba(239, 68, 68, 0.08)", stroke: "rgba(239, 68, 68, 0.4)", strokeWidth: "2", strokeDasharray: "5,5" }),
                                
                                // Labels
                                React.createElement('text', { x: "400", y: "70", textAnchor: "middle", className: "text-lg font-bold fill-blue-700" }, "Financial Power"),
                                React.createElement('text', { x: "630", y: "305", textAnchor: "middle", className: "text-lg font-bold fill-green-700" }, "Decision-making"),
                                React.createElement('text', { x: "400", y: "540", textAnchor: "middle", className: "text-lg font-bold fill-purple-700" }, "Ideational Power"),
                                React.createElement('text', { x: "170", y: "305", textAnchor: "middle", className: "text-lg font-bold fill-red-700" }, "Narrative Power"),
                                
                                // Organizations
                                ...filteredOrgs.map((org) =>
                                    React.createElement('circle', {
                                        key: org.id,
                                        cx: org.position.x,
                                        cy: org.position.y,
                                        r: getOrgSize(org),
                                        fill: getOrgColor(org),
                                        stroke: hoveredOrg?.id === org.id || selectedOrg?.id === org.id ? "#1f2937" : "white",
                                        strokeWidth: hoveredOrg?.id === org.id || selectedOrg?.id === org.id ? "2" : "1",
                                        opacity: hoveredOrg && hoveredOrg.id !== org.id ? 0.6 : 0.85,
                                        className: "cursor-pointer transition-all duration-200",
                                        onClick: () => setSelectedOrg(selectedOrg?.id === org.id ? null : org),
                                        onMouseEnter: () => setHoveredOrg(org),
                                        onMouseLeave: () => setHoveredOrg(null)
                                    })
                                ),
                                
                                // Tooltip
                                hoveredOrg && React.createElement('g', {},
                                    React.createElement('rect', {
                                        x: hoveredOrg.position.x + 10,
                                        y: hoveredOrg.position.y - 30,
                                        width: Math.max(150, hoveredOrg.name.length * 8 + 20),
                                        height: "50",
                                        fill: "rgba(0, 0, 0, 0.8)",
                                        rx: "4"
                                    }),
                                    React.createElement('text', {
                                        x: hoveredOrg.position.x + 20,
                                        y: hoveredOrg.position.y - 10,
                                        fill: "white",
                                        className: "text-sm font-semibold"
                                    }, hoveredOrg.name),
                                    React.createElement('text', {
                                        x: hoveredOrg.position.x + 20,
                                        y: hoveredOrg.position.y + 5,
                                        fill: "white",
                                        className: "text-xs"
                                    }, hoveredOrg.powerTypes.join(', ') || 'No power types')
                                )
                            )
                        )
                    ),
                    
                    // Instructions
                    React.createElement('div', { className: "mt-6 bg-blue-50 rounded-xl p-4" },
                        React.createElement('h4', { className: "font-semibold text-blue-800 mb-2" }, "How to read this map:"),
                        React.createElement('ul', { className: "text-sm text-blue-700 space-y-1" },
                            React.createElement('li', {}, "• Organizations are positioned based on their power shifting focus areas"),
                            React.createElement('li', {}, "• Overlapping areas show organizations working across multiple power types"),
                            React.createElement('li', {}, "• Larger dots indicate organizations with broader power focus"),
                            React.createElement('li', {}, "• Click on any organization to see detailed information"),
                            React.createElement('li', {}, "• Use the filter dropdown to focus on specific power types")
                        )
                    )
                )
            );
        };

        ReactDOM.render(React.createElement(PowerShiftingMap), document.getElementById('root'));
    </script>
</body>
</html>
