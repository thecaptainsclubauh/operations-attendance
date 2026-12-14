<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Captain's Club - Attendance</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        navy: {
                            800: '#0B192C',
                            900: '#1E3E62',
                            950: '#000F1D'
                        },
                        gold: {
                            400: '#F3C623',
                            500: '#E0A906',
                            600: '#B8860B'
                        }
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    }
                }
            }
        }
    </script>
    <style>
        .glow-gold {
            box-shadow: 0 0 15px rgba(243, 198, 35, 0.25);
        }
    </style>
</head>
<body class="bg-slate-900 text-slate-100 font-sans min-h-screen flex flex-col justify-between">

    <header class="bg-navy-800 border-b border-navy-900 sticky top-0 z-40 shadow-lg">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3 flex justify-between items-center">
            <div class="flex items-center space-x-3">
                <div class="w-10 h-10 rounded-full bg-gold-400 text-navy-950 flex items-center justify-center font-bold text-xl shadow-md">
                    <i class="fa-solid fa-anchor"></i>
                </div>
                <div>
                    <h1 class="text-xl font-bold tracking-wide text-white">THE CAPTAIN'S CLUB</h1>
                    <p class="text-xs text-gold-400 font-medium tracking-wider uppercase">Attendance Portal</p>
                </div>
            </div>

            <!-- Navigation / Mode Tabs -->
            <div class="flex items-center space-x-2 bg-navy-950 p-1.5 rounded-xl border border-slate-800">
                <button id="navEmployeeBtn" onclick="switchTab('employee')" class="px-4 py-2 text-xs sm:text-sm font-semibold rounded-lg bg-gold-400 text-navy-950 shadow transition-all duration-200">
                    <i class="fa-solid fa-user-check mr-1.5"></i> Employee
                </button>
                <button id="navSupervisorBtn" onclick="switchTab('supervisor')" class="px-4 py-2 text-xs sm:text-sm font-semibold rounded-lg text-slate-300 hover:text-white transition-all duration-200">
                    <i class="fa-solid fa-user-shield mr-1.5"></i> Supervisor
                </button>
            </div>
        </div>
    </header>

    <main class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-6 flex-grow w-full">

        <!-- Live Clock & Location Method Bar -->
        <div class="bg-navy-800/80 backdrop-blur border border-slate-800 rounded-2xl p-4 mb-6 flex flex-col md:flex-row items-center justify-between gap-4 shadow-xl">
            <div class="flex items-center space-x-4">
                <div class="bg-navy-950 p-3 rounded-xl border border-slate-800 text-gold-400 text-2xl relative">
                    <i class="fa-solid fa-clock"></i>
                    <span class="absolute -top-1 -right-1 flex h-3 w-3">
                        <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span>
                        <span class="relative inline-flex rounded-full h-3 w-3 bg-emerald-500"></span>
                    </span>
                </div>
                <div>
                    <div class="flex items-center space-x-2">
                        <div id="liveClock" class="text-2xl font-bold tracking-tight text-white font-mono">--:--:-- --</div>
                        <span class="px-2 py-0.5 rounded text-[10px] font-bold bg-emerald-500/20 text-emerald-400 border border-emerald-500/30 flex items-center">
                            <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-pulse mr-1"></span> LIVE
                        </span>
                    </div>
                    <div id="liveDate" class="text-xs text-slate-400">Loading date...</div>
                </div>
            </div>

            <div class="flex flex-wrap items-center gap-3 w-full md:w-auto justify-end">
                <!-- Location Verification Selector -->
                <div class="bg-navy-950 px-3 py-1.5 rounded-xl border border-slate-800 flex items-center space-x-2 text-xs">
                    <i class="fa-solid fa-shield-halved text-gold-400"></i>
                    <span class="text-slate-400 font-medium">Verify By:</span>
                    <select id="locationMethodSelect" onchange="switchLocationMethod()" class="bg-navy-800 text-white font-bold text-xs rounded-lg px-2 py-1 border border-slate-700 focus:outline-none focus:border-gold-400">
                        <option value="gps">GPS Geofence</option>
                        <option value="pin">Daily Marina PIN</option>
                        <option value="wifi">Marina Wi-Fi Network</option>
                        <option value="qr">On-Site QR Code</option>
                    </select>
                </div>

                <!-- GPS Distance Pill & Enable GPS Button -->
                <button id="enableGpsBtn" onclick="handleGpsPillClick()" class="bg-gold-400 hover:bg-gold-500 text-navy-950 font-bold px-3 py-2 rounded-xl text-xs flex items-center space-x-1.5 shadow transition">
                    <i class="fa-solid fa-location-crosshairs text-sm"></i>
                    <span id="enableGpsBtnText">Enable GPS</span>
                </button>

                <div id="gpsPill" onclick="handleGpsPillClick()" class="bg-navy-950 px-3.5 py-2 rounded-xl border border-slate-800 flex items-center space-x-2.5 text-xs cursor-pointer hover:border-slate-700 transition" title="Click to unblock or view location status">
                    <span id="gpsDot" class="w-2.5 h-2.5 rounded-full bg-amber-500 animate-pulse flex-shrink-0"></span>
                    <div class="flex flex-col">
                        <span id="gpsDistanceText" class="text-slate-300">Acquiring Geofence Location...</span>
                        <span id="gpsCoordsDisplay" class="text-[10px] text-slate-400 font-mono hidden">--</span>
                    </div>
                </div>

                <button onclick="openLocationHelpModal()" class="text-slate-400 hover:text-gold-400 text-xs px-2 py-1 rounded-lg border border-slate-800 hover:border-gold-400/50 transition flex items-center space-x-1" title="Location Help Guide">
                    <i class="fa-solid fa-circle-question text-xs"></i>
                    <span class="hidden sm:inline">GPS Help</span>
                </button>

                <!-- Simulation Toggle -->
                <label class="cursor-pointer flex items-center space-x-2 bg-navy-950 px-3 py-2 rounded-xl border border-slate-800 text-xs">
                    <input type="checkbox" id="gpsOverrideToggle" onchange="updateGPSUI()" class="form-checkbox h-4 w-4 text-gold-400 rounded focus:ring-0 bg-slate-800 border-slate-700">
                    <span class="text-slate-300">Bypass GPS <span class="text-gold-400 text-[10px]">(Demo Mode)</span></span>
                </label>
            </div>
        </div>

        <!-- EMPLOYEE VIEW -->
        <div id="employeeView" class="grid grid-cols-1 lg:grid-cols-12 gap-6">

            <!-- Form & Controls Panel -->
            <div class="lg:col-span-5 space-y-6">
                <div class="bg-navy-800 border border-slate-800 rounded-2xl p-6 shadow-xl relative overflow-hidden">
                    <div class="absolute -right-8 -bottom-8 opacity-5 text-gold-400 text-9xl pointer-events-none">
                        <i class="fa-solid fa-anchor"></i>
                    </div>

                    <h2 class="text-lg font-bold text-white mb-4 flex items-center">
                        <i class="fa-solid fa-id-card text-gold-400 mr-2"></i> Select Employee & Location
                    </h2>

                    <!-- Employee Select -->
                    <div class="mb-4">
                        <label class="block text-xs font-medium text-slate-300 mb-1">Employee Name</label>
                        <select id="employeeSelect" onchange="handleEmployeeChange()" class="w-full bg-navy-950 border border-slate-700 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-gold-400 transition">
                            <option value="">-- Choose Employee --</option>
                        </select>
                    </div>

                    <!-- Marina Select -->
                    <div class="mb-6">
                        <label class="block text-xs font-medium text-slate-300 mb-1">Marina Branch</label>
                        <select id="marinaSelect" onchange="handleMarinaChange()" class="w-full bg-navy-950 border border-slate-700 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-gold-400 transition">
                            <option value="Emirates Palace Marina">Emirates Palace Marina</option>
                            <option value="Yas Marina">Yas Marina</option>
                            <option value="Al Qana Marina">Al Qana Marina</option>
                            <option value="Al Saadiyat Marina">Al Saadiyat Marina</option>
                        </select>
                    </div>

                    <!-- Face Registration Badge Status -->
                    <div id="registrationBadge" class="p-3 bg-navy-950/80 rounded-xl border border-slate-800 flex items-center justify-between mb-4">
                        <div class="flex items-center space-x-3">
                            <div id="regIcon" class="w-8 h-8 rounded-full bg-slate-800 flex items-center justify-center text-slate-400 text-sm">
                                <i class="fa-solid fa-user-xmark"></i>
                            </div>
                            <div>
                                <div id="regStatusTitle" class="text-xs font-bold text-white">Select an Employee</div>
                                <div id="regStatusSub" class="text-[11px] text-slate-400">Status will update here</div>
                            </div>
                        </div>
                        <button id="registerFaceBtn" type="button" onclick="startFaceRegistration()" class="hidden px-3 py-1.5 bg-gold-400 hover:bg-gold-500 text-navy-950 font-bold rounded-lg text-xs transition">
                            <i class="fa-solid fa-camera mr-1"></i> Register
                        </button>
                    </div>

                    <!-- Live Punch Time Display Banner -->
                    <div class="mb-4 bg-navy-950/90 p-3 rounded-xl border border-slate-800/80 flex justify-between items-center text-xs">
                        <div class="flex items-center space-x-2 text-slate-400">
                            <i class="fa-solid fa-business-time text-gold-400"></i>
                            <span>Punch Clock Time:</span>
                        </div>
                        <div id="cardLiveClock" class="font-mono font-bold text-gold-400 text-sm tracking-wider">--:--:-- --</div>
                    </div>

                    <!-- Punch Buttons -->
                    <div class="grid grid-cols-2 gap-3 mb-4">
                        <button id="punchInBtn" onclick="attemptPunch('Punch In')" class="w-full py-3 bg-emerald-600 hover:bg-emerald-500 text-white font-bold rounded-xl text-sm shadow-lg transition flex items-center justify-center space-x-2 disabled:opacity-40 disabled:cursor-not-allowed disabled:hover:bg-emerald-600">
                            <i class="fa-solid fa-right-to-bracket"></i>
                            <span>Punch In</span>
                        </button>
                        <button id="punchOutBtn" onclick="attemptPunch('Punch Out')" class="w-full py-3 bg-rose-600 hover:bg-rose-500 text-white font-bold rounded-xl text-sm shadow-lg transition flex items-center justify-center space-x-2 disabled:opacity-40 disabled:cursor-not-allowed disabled:hover:bg-rose-600">
                            <i class="fa-solid fa-right-from-bracket"></i>
                            <span>Punch Out</span>
                        </button>
                    </div>

                    <!-- Employee Live Stats Summary Card -->
                    <div id="employeeStatsCard" class="hidden bg-navy-950 p-3.5 rounded-xl border border-slate-800 text-xs space-y-2.5">
                        <div class="flex justify-between items-center border-b border-slate-800/80 pb-2">
                            <span class="text-slate-400">Current Status:</span>
                            <span id="currentStatusBadge" class="px-2.5 py-0.5 rounded-full text-[10px] font-bold bg-slate-800 text-slate-400">OFF CLOCK</span>
                        </div>
                        <!-- Live Active Shift Running Counter -->
                        <div id="activeShiftTimerRow" class="hidden bg-emerald-950/40 border border-emerald-500/30 p-2.5 rounded-lg flex justify-between items-center">
                            <div class="flex items-center space-x-2 text-emerald-400 font-semibold">
                                <span class="relative flex h-2 w-2">
                                  <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span>
                                  <span class="relative inline-flex rounded-full h-2 w-2 bg-emerald-500"></span>
                                </span>
                                <i class="fa-solid fa-stopwatch text-emerald-400"></i>
                                <span>Active Shift Timer:</span>
                            </div>
                            <span id="activeShiftTimerDisplay" class="font-mono text-sm font-extrabold text-emerald-400 tracking-wider">00:00:00</span>
                        </div>
                        <div class="flex justify-between items-center">
                            <span class="text-slate-400">Last Punch:</span>
                            <span id="lastPunchDisplay" class="font-mono text-white">--:--</span>
                        </div>
                        <div class="flex justify-between items-center">
                            <span class="text-slate-400">Today's Total Hours:</span>
                            <span id="todayHoursDisplay" class="font-mono font-bold text-gold-400">00h 00m 00s</span>
                        </div>
                    </div>
                </div>

                <!-- Location Verification Detail Box -->
                <div class="bg-navy-800 border border-slate-800 rounded-2xl p-4 shadow-xl">
                    <div class="flex items-start space-x-3">
                        <i id="locMethodIcon" class="fa-solid fa-map-location-dot text-gold-400 text-lg mt-0.5"></i>
                        <div class="text-xs w-full">
                            <div class="flex justify-between items-center mb-0.5">
                                <span id="marinaCardTitle" class="font-bold text-white block">Required Marina Coordinates</span>
                                <button id="refreshGpsCardBtn" onclick="requestDeviceGPS()" class="text-[10px] text-gold-400 hover:underline flex items-center gap-1">
                                    <i class="fa-solid fa-rotate text-[9px]"></i> Refresh GPS
                                </button>
                            </div>

                            <div id="gpsDetailBox" class="block">
                                <span id="marinaCoordsText" class="text-slate-400 font-mono text-[11px] block">Lat: 24.4666990 | Long: 54.3112230</span>
                                <div id="userLocationDetail" class="mt-1 pt-1 border-t border-slate-800/60 text-slate-400 flex flex-wrap justify-between">
                                    <span>Allowed Radius: <strong class="text-gold-400">20 Meters</strong></span>
                                    <span id="deviceLocationStatus" class="text-slate-400">Device GPS: Waiting...</span>
                                </div>
                            </div>

                            <div id="pinDetailBox" class="hidden mt-2">
                                <label class="block text-[11px] text-slate-300 mb-1 font-semibold">Enter Today's Marina Passcode:</label>
                                <div class="flex space-x-2">
                                    <input type="password" id="marinaPinInput" maxlength="6" placeholder="Enter PIN (e.g. 1234)" class="bg-navy-950 border border-slate-700 rounded-lg px-3 py-1.5 text-white font-mono text-xs w-full focus:outline-none focus:border-gold-400">
                                    <button onclick="verifyMarinaPin()" class="bg-gold-400 text-navy-950 font-bold px-3 py-1.5 rounded-lg text-xs hover:bg-gold-500 transition">
                                        Verify
                                    </button>
                                </div>
                                <span id="pinStatusMsg" class="text-[10px] text-slate-400 mt-1 block">Default Marina PIN: <strong class="text-gold-400">1234</strong></span>
                            </div>

                            <div id="wifiDetailBox" class="hidden mt-2">
                                <div class="bg-navy-950 p-2.5 rounded-xl border border-slate-800 flex justify-between items-center">
                                    <div>
                                        <div class="text-[11px] text-white font-semibold flex items-center gap-1">
                                            <i class="fa-solid fa-wifi text-emerald-400"></i> <span id="wifiNetworkName">CaptainsClub_Marina_Guest</span>
                                        </div>
                                        <div id="wifiIpDisplay" class="text-[10px] text-slate-400 font-mono">Matched Marina Subnet</div>
                                    </div>
                                    <span class="px-2 py-0.5 rounded bg-emerald-500/20 text-emerald-400 text-[10px] font-bold border border-emerald-500/30">
                                        CONNECTED
                                    </span>
                                </div>
                            </div>

                            <div id="qrDetailBox" class="hidden mt-2">
                                <div class="bg-navy-950 p-2.5 rounded-xl border border-slate-800 text-center">
                                    <p class="text-[11px] text-slate-300 mb-1"><i class="fa-solid fa-qrcode text-gold-400 mr-1"></i> Scan Marina Station QR Code during photo verification</p>
                                    <span class="text-[10px] text-emerald-400 font-semibold">Ready for camera scan</span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Camera & Scanner Interface Panel -->
            <div class="lg:col-span-7">
                <div class="bg-navy-800 border border-slate-800 rounded-2xl p-6 shadow-xl h-full flex flex-col justify-between">
                    <div>
                        <div class="flex justify-between items-center mb-4">
                            <h3 class="text-lg font-bold text-white flex items-center">
                                <i class="fa-solid fa-camera text-gold-400 mr-2"></i> Biometric Face Verification
                            </h3>
                            <span id="cameraStatusTag" class="px-2.5 py-1 rounded-full text-[11px] font-semibold bg-slate-800 text-slate-300">
                                Camera Standby
                            </span>
                        </div>

                        <!-- Video Viewport Container -->
                        <div class="relative w-full aspect-video bg-navy-950 rounded-xl overflow-hidden border border-slate-800 flex items-center justify-center">
                            
                            <video id="webcam" autoplay playsinline class="w-full h-full object-cover transform -scale-x-100 hidden"></video>
                            <canvas id="faceCanvas" class="hidden"></canvas>

                            <!-- Placeholder graphic when camera off -->
                            <div id="camPlaceholder" class="text-center p-6">
                                <div class="w-16 h-16 rounded-full bg-slate-800/80 border border-slate-700 flex items-center justify-center text-slate-500 text-2xl mx-auto mb-3">
                                    <i class="fa-solid fa-user-viewfinder"></i>
                                </div>
                                <p class="text-xs text-slate-400">Camera activates when you click Register or Punch</p>
                            </div>

                            <!-- Face Overlay Frame & Photo Preview -->
                            <div id="scanOverlay" class="hidden absolute inset-0 pointer-events-none flex flex-col items-center justify-start pt-2 z-10">
                                <div id="ovalFrame" class="w-64 sm:w-72 h-48 sm:h-52 border-2 border-solid border-gold-400 rounded-full relative overflow-hidden glow-gold bg-transparent flex items-center justify-center">
                                    <img id="photoPreviewImg" class="hidden w-full h-full object-cover rounded-full" alt="Captured Face Preview">
                                </div>
                                <span id="scanMessage" class="mt-2 bg-navy-950/80 backdrop-blur px-3 py-1 rounded-full text-xs font-medium text-gold-400 border border-gold-400/30">
                                    Position full face inside the oval frame
                                </span>
                            </div>
                        </div>

                        <!-- Manual Capture Control Bar -->
                        <div id="cameraActionControls" class="hidden mt-4 flex flex-col sm:flex-row items-center justify-center gap-3 bg-navy-950/80 p-3 rounded-xl border border-slate-800">
                            <!-- Stage 1: Initial Capture -->
                            <button id="captureBtn" type="button" onclick="handleManualCapture()" class="w-full sm:w-auto px-6 py-2.5 bg-gold-400 hover:bg-gold-500 active:scale-95 text-navy-950 font-bold rounded-xl text-xs sm:text-sm shadow-lg transition flex items-center justify-center space-x-2">
                                <i class="fa-solid fa-camera"></i>
                                <span id="captureBtnText">Capture Photo</span>
                            </button>

                            <!-- Stage 2: Preview Confirmation / Retake -->
                            <button id="confirmBtn" type="button" onclick="confirmCapturedPhoto()" class="hidden w-full sm:w-auto px-6 py-2.5 bg-emerald-500 hover:bg-emerald-600 active:scale-95 text-white font-bold rounded-xl text-xs sm:text-sm shadow-lg transition flex items-center justify-center space-x-2">
                                <i class="fa-solid fa-check"></i>
                                <span id="confirmBtnText">Confirm Photo</span>
                            </button>
                            <button id="retakeBtn" type="button" onclick="retakePhoto()" class="hidden w-full sm:w-auto px-4 py-2.5 bg-amber-600 hover:bg-amber-500 text-white font-medium rounded-xl text-xs transition flex items-center justify-center space-x-1">
                                <i class="fa-solid fa-rotate-left mr-1"></i>
                                <span>Retake</span>
                            </button>

                            <button id="cancelCamBtn" type="button" onclick="stopWebcam()" class="w-full sm:w-auto px-4 py-2.5 bg-slate-800 hover:bg-slate-700 text-slate-300 font-medium rounded-xl text-xs transition flex items-center justify-center space-x-1">
                                <i class="fa-solid fa-xmark mr-1"></i>
                                <span>Cancel</span>
                            </button>
                        </div>
                    </div>

                    <!-- Registered Preview Gallery -->
                    <div class="mt-6 pt-4 border-t border-slate-800">
                        <div class="text-xs font-semibold text-slate-400 mb-2">Employee Facial Profile:</div>
                        <div id="registeredFacePreview" class="flex items-center space-x-3 bg-navy-950 p-2.5 rounded-xl border border-slate-800 min-h-[58px]">
                            <p class="text-xs text-slate-500 italic">No employee selected</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- SUPERVISOR VIEW -->
        <div id="supervisorView" class="hidden space-y-6">

            <!-- Supervisor Login Card -->
            <div id="supLoginCard" class="max-w-md mx-auto bg-navy-800 border border-slate-800 rounded-2xl p-6 shadow-2xl">
                <div class="text-center mb-6">
                    <div class="w-12 h-12 bg-gold-400/10 text-gold-400 rounded-2xl border border-gold-400/20 flex items-center justify-center text-xl mx-auto mb-2">
                        <i class="fa-solid fa-lock"></i>
                    </div>
                    <h2 class="text-xl font-bold text-white">Supervisor Portal</h2>
                    <p class="text-xs text-slate-400">Enter your credentials to access logs & overrides</p>
                </div>

                <form onsubmit="handleSupervisorLogin(event)" class="space-y-4">
                    <div>
                        <label class="block text-xs font-medium text-slate-300 mb-1">Username</label>
                        <input type="text" id="supUsername" value="supervisor" required class="w-full bg-navy-950 border border-slate-700 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-gold-400">
                    </div>
                    <div>
                        <label class="block text-xs font-medium text-slate-300 mb-1">Password</label>
                        <input type="password" id="supPassword" value="admin123" required class="w-full bg-navy-950 border border-slate-700 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-gold-400">
                    </div>
                    <div id="loginError" class="hidden text-xs text-rose-400 bg-rose-500/10 p-2.5 rounded-lg border border-rose-500/20 text-center">
                        Invalid credentials. Try supervisor / admin123
                    </div>
                    <button type="submit" class="w-full bg-gold-400 hover:bg-gold-500 text-navy-950 font-bold py-2.5 rounded-xl shadow transition text-sm">
                        Sign In
                    </button>
                </form>
            </div>

            <!-- Supervisor Content Dashboard -->
            <div id="supDashboard" class="hidden space-y-6">

                <!-- Header Actions Bar -->
                <div class="bg-navy-800 border border-slate-800 rounded-2xl p-5 shadow-xl flex flex-col md:flex-row justify-between items-start md:items-center gap-4">
                    <div>
                        <span class="bg-gold-400/10 text-gold-400 border border-gold-400/20 px-2.5 py-1 rounded-full text-xs font-bold">
                            Supervisor Active
                        </span>
                        <h2 class="text-xl font-bold text-white mt-1">Management Dashboard</h2>
                    </div>

                    <div class="flex items-center space-x-3">
                        <button onclick="openSupervisorOverrideModal()" class="bg-gold-400 hover:bg-gold-500 text-navy-950 font-bold px-4 py-2 rounded-xl text-xs shadow transition flex items-center space-x-2">
                            <i class="fa-solid fa-user-plus"></i>
                            <span>Manual Punch Override</span>
                        </button>
                        <button onclick="supervisorLogout()" class="bg-slate-800 hover:bg-slate-700 text-slate-300 px-3 py-2 rounded-xl text-xs font-medium transition">
                            <i class="fa-solid fa-right-from-bracket"></i>
                        </button>
                    </div>
                </div>

                <!-- Filters & Export Bar -->
                <div class="bg-navy-800 border border-slate-800 rounded-2xl p-5 shadow-xl space-y-4">
                    <div class="flex justify-between items-center">
                        <h3 class="text-sm font-bold text-white uppercase tracking-wider">
                            <i class="fa-solid fa-filter text-gold-400 mr-2"></i> Attendance Filters
                        </h3>
                        <button onclick="exportToCSV()" class="bg-emerald-600 hover:bg-emerald-500 text-white font-bold px-3.5 py-1.5 rounded-lg text-xs transition flex items-center space-x-1.5">
                            <i class="fa-solid fa-file-excel"></i>
                            <span>Export CSV</span>
                        </button>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
                        <div>
                            <label class="block text-xs text-slate-400 mb-1">Start Date</label>
                            <input type="date" id="filterStartDate" onchange="renderAttendanceTable()" class="w-full bg-navy-950 border border-slate-700 rounded-xl px-3 py-2 text-xs text-white">
                        </div>
                        <div>
                            <label class="block text-xs text-slate-400 mb-1">End Date</label>
                            <input type="date" id="filterEndDate" onchange="renderAttendanceTable()" class="w-full bg-navy-950 border border-slate-700 rounded-xl px-3 py-2 text-xs text-white">
                        </div>
                        <div>
                            <label class="block text-xs text-slate-400 mb-1">Employee</label>
                            <select id="filterEmployee" onchange="renderAttendanceTable()" class="w-full bg-navy-950 border border-slate-700 rounded-xl px-3 py-2 text-xs text-white">
                                <option value="ALL">All Employees</option>
                            </select>
                        </div>
                        <div>
                            <label class="block text-xs text-slate-400 mb-1">Marina Branch</label>
                            <select id="filterMarina" onchange="renderAttendanceTable()" class="w-full bg-navy-950 border border-slate-700 rounded-xl px-3 py-2 text-xs text-white">
                                <option value="ALL">All Marinas</option>
                                <option value="Emirates Palace Marina">Emirates Palace Marina</option>
                                <option value="Yas Marina">Yas Marina</option>
                                <option value="Al Qana Marina">Al Qana Marina</option>
                                <option value="Al Saadiyat Marina">Al Saadiyat Marina</option>
                            </select>
                        </div>
                    </div>
                </div>

                <div class="bg-navy-800 border border-slate-800 rounded-2xl p-5 shadow-xl space-y-4">
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-2">
                        <div>
                            <h3 class="text-sm font-bold text-white uppercase tracking-wider flex items-center">
                                <i class="fa-solid fa-clock-rotate-left text-gold-400 mr-2"></i> Accumulated Employee Hours Summary
                            </h3>
                            <p class="text-xs text-slate-400">Total worked hours per employee for the selected date range & filters</p>
                        </div>
                        <div class="bg-navy-950 border border-slate-800 px-3.5 py-1.5 rounded-xl text-xs flex items-center gap-2">
                            <span class="text-slate-400 font-medium">Grand Total Hours:</span>
                            <span id="grandTotalHoursDisplay" class="font-mono font-extrabold text-gold-400">0h 00m</span>
                        </div>
                    </div>

                    <!-- Cards Grid for Each Employee's Worked Hours -->
                    <div id="employeeHoursSummaryGrid" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3">
                        <!-- Dynamic Employee Summary Cards Inserted Here -->
                    </div>
                </div>

                <!-- Table Logs -->
                <div class="bg-navy-800 border border-slate-800 rounded-2xl shadow-xl overflow-hidden">
                    <div class="overflow-x-auto">
                        <table class="w-full text-left text-xs">
                            <thead class="bg-navy-950 text-slate-400 border-b border-slate-800 uppercase tracking-wider font-semibold">
                                <tr>
                                    <th class="px-4 py-3.5">Timestamp</th>
                                    <th class="px-4 py-3.5">Employee</th>
                                    <th class="px-4 py-3.5">Action</th>
                                    <th class="px-4 py-3.5">Marina</th>
                                    <th class="px-4 py-3.5">GPS Location</th>
                                    <th class="px-4 py-3.5">Session Hours</th>
                                    <th class="px-4 py-3.5">Method</th>
                                </tr>
                            </thead>
                            <tbody id="attendanceTableBody" class="divide-y divide-slate-800/60 text-slate-300">
                                <!-- Dynamic Rows Inserted Here -->
                            </tbody>
                        </table>
                    </div>
                    <div id="tableEmptyState" class="p-8 text-center text-slate-500 hidden">
                        No attendance records match your current filters.
                    </div>
                </div>
            </div>

        </div>

    </main>

    <!-- Footer -->
    <footer class="bg-navy-950 border-t border-slate-800/80 py-4 text-center text-xs text-slate-500">
        The Captain's Club &copy; <span id="year"></span> | Attendance & Biometric System
    </footer>

    <!-- MODAL: Outside Geofence Warning -->
    <div id="warningModal" class="fixed inset-0 bg-slate-950/80 backdrop-blur-sm z-50 flex items-center justify-center p-4 hidden">
        <div class="bg-navy-800 border border-rose-500/40 rounded-2xl p-6 max-w-sm w-full shadow-2xl text-center">
            <div class="w-14 h-14 bg-rose-500/10 text-rose-500 rounded-full flex items-center justify-center text-2xl mx-auto mb-4 border border-rose-500/20">
                <i class="fa-solid fa-location-crosshairs"></i>
            </div>
            <h3 id="warningModalTitle" class="text-lg font-bold text-white mb-2">Location Restriction</h3>
            <p id="warningModalMessage" class="text-xs text-slate-300 mb-6 leading-relaxed">
                You are currently outside marina location, please go to the marina or contact your supervisor
            </p>
            <div class="flex flex-col gap-2">
                <button onclick="openLocationHelpModal()" class="w-full bg-slate-800 hover:bg-slate-700 text-gold-400 font-semibold py-2 rounded-xl text-xs transition border border-gold-400/20 flex items-center justify-center gap-1.5">
                    <i class="fa-solid fa-gear text-xs"></i>
                    <span>How to Enable Browser GPS Location</span>
                </button>
                <button onclick="enableDemoAndCloseModal()" class="w-full bg-gold-400 hover:bg-gold-500 text-navy-950 font-bold py-2.5 rounded-xl text-xs transition">
                    Enable GPS Bypass (Demo Mode)
                </button>
                <button onclick="closeModal('warningModal')" class="w-full bg-slate-700 hover:bg-slate-600 text-white font-bold py-2 rounded-xl text-xs transition">
                    Understand & Close
                </button>
            </div>
        </div>
    </div>

    <!-- MODAL: How to Enable Device Location Guide -->
    <div id="locationHelpModal" class="fixed inset-0 bg-slate-950/80 backdrop-blur-sm z-50 flex items-center justify-center p-4 hidden">
        <div class="bg-navy-800 border border-slate-700 rounded-2xl p-6 max-w-md w-full shadow-2xl text-left relative">
            <button onclick="closeModal('locationHelpModal')" class="absolute top-4 right-4 text-slate-400 hover:text-white text-lg">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div class="flex items-center space-x-3 mb-4">
                <div class="w-10 h-10 rounded-xl bg-gold-400/10 text-gold-400 border border-gold-400/20 flex items-center justify-center text-lg">
                    <i class="fa-solid fa-location-arrow"></i>
                </div>
                <div>
                    <h3 class="text-base font-bold text-white">Unblock Location Permission</h3>
                    <p class="text-xs text-slate-400">Steps to allow GPS access in your browser</p>
                </div>
            </div>

            <!-- Notice for embedded iframe / preview environment -->
            <div id="iframeNotice" class="bg-amber-500/10 border border-amber-500/30 text-amber-300 text-xs p-3 rounded-xl mb-4 leading-relaxed">
                <i class="fa-solid fa-triangle-exclamation text-amber-400 mr-1"></i>
                <strong>Embedded Preview Security:</strong> Browsers restrict Geolocation API inside sandboxed preview windows. To test without browser popups, switch to <strong>Daily Marina PIN</strong> or toggle <strong>Bypass GPS (Demo Mode)</strong>.
            </div>

            <div class="space-y-3 text-xs text-slate-300 mb-6 max-h-80 overflow-y-auto pr-1">
                <div class="bg-navy-950 p-3 rounded-xl border border-slate-800">
                    <div class="font-bold text-white mb-1 flex items-center text-gold-400">
                        <i class="fa-brands fa-chrome mr-1.5"></i> Google Chrome / Microsoft Edge
                    </div>
                    <ol class="list-decimal list-inside space-y-1 text-slate-400">
                        <li>Click the <strong>Tune / Padlock icon</strong> <i class="fa-solid fa-sliders text-[10px]"></i> in the left of the address bar.</li>
                        <li>Locate <strong>Location</strong> permission and change it to <span class="text-emerald-400 font-semibold">Allow</span>.</li>
                        <li>Click <strong>Retry Location Request</strong> below.</li>
                    </ol>
                </div>

                <div class="bg-navy-950 p-3 rounded-xl border border-slate-800">
                    <div class="font-bold text-white mb-1 flex items-center text-gold-400">
                        <i class="fa-brands fa-apple mr-1.5"></i> iOS Safari & macOS
                    </div>
                    <ol class="list-decimal list-inside space-y-1 text-slate-400">
                        <li>Tap <strong>'aA'</strong> in the Safari search bar &rarr; <strong>Website Settings</strong>.</li>
                        <li>Set <strong>Location</strong> to <span class="text-emerald-400 font-semibold">Allow</span>.</li>
                        <li>If prompt was permanently blocked: Open iOS <strong>Settings &rarr; Privacy & Security &rarr; Location Services</strong>.</li>
                    </ol>
                </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                <button onclick="requestDeviceGPS(); closeModal('locationHelpModal');" class="bg-gold-400 hover:bg-gold-500 text-navy-950 font-bold py-2.5 rounded-xl text-xs transition flex items-center justify-center gap-1.5">
                    <i class="fa-solid fa-rotate"></i>
                    <span>Retry Request</span>
                </button>
                <button onclick="switchToPinModeAndClose()" class="bg-slate-800 hover:bg-slate-700 text-white font-bold py-2.5 rounded-xl text-xs transition border border-slate-700 flex items-center justify-center gap-1.5">
                    <i class="fa-solid fa-key text-gold-400"></i>
                    <span>Use Marina Passcode</span>
                </button>
            </div>
        </div>
    </div>

    <!-- MODAL: Supervisor Manual Override Punch -->
    <div id="supOverrideModal" class="fixed inset-0 bg-slate-950/80 backdrop-blur-sm z-50 flex items-center justify-center p-4 hidden">
        <div class="bg-navy-800 border border-slate-800 rounded-2xl p-6 max-w-md w-full shadow-2xl">
            <div class="flex justify-between items-center mb-4">
                <h3 class="text-base font-bold text-white flex items-center">
                    <i class="fa-solid fa-user-shield text-gold-400 mr-2"></i> Supervisor Manual Punch
                </h3>
                <button onclick="closeModal('supOverrideModal')" class="text-slate-400 hover:text-white">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <div class="space-y-4">
                <div>
                    <label class="block text-xs font-medium text-slate-300 mb-1">Target Employee</label>
                    <select id="supOverrideEmployee" onchange="updateSupModalStatus()" class="w-full bg-navy-950 border border-slate-700 rounded-xl px-3 py-2 text-xs text-white">
                    </select>
                </div>
                <!-- Real-time Status Badge for Selected Employee -->
                <div id="supOverrideStatusBox" class="bg-navy-950 p-2.5 rounded-xl border border-slate-800 flex justify-between items-center text-xs">
                    <span class="text-slate-400 font-medium">Current Clock Status:</span>
                    <span id="supModalEmpStatus" class="px-2.5 py-0.5 rounded-full text-[10px] font-bold bg-slate-800 text-slate-400">OFF CLOCK</span>
                </div>
                <div>
                    <label class="block text-xs font-medium text-slate-300 mb-1">Marina Branch</label>
                    <select id="supOverrideMarina" class="w-full bg-navy-950 border border-slate-700 rounded-xl px-3 py-2 text-xs text-white">
                        <option value="Emirates Palace Marina">Emirates Palace Marina</option>
                        <option value="Yas Marina">Yas Marina</option>
                        <option value="Al Qana Marina">Al Qana Marina</option>
                        <option value="Al Saadiyat Marina">Al Saadiyat Marina</option>
                    </select>
                </div>
                <div>
                    <label class="block text-xs font-medium text-slate-300 mb-1">Action Type</label>
                    <select id="supOverrideAction" class="w-full bg-navy-950 border border-slate-700 rounded-xl px-3 py-2 text-xs text-white">
                        <option value="Punch In">Punch In</option>
                        <option value="Punch Out">Punch Out</option>
                    </select>
                </div>
                <div id="supValidationMsg" class="hidden text-xs text-amber-400 bg-amber-500/10 p-2.5 rounded-lg border border-amber-500/20">
                </div>
                <div class="pt-2 flex justify-end space-x-2">
                    <button onclick="closeModal('supOverrideModal')" class="px-4 py-2 bg-slate-800 text-slate-300 rounded-xl text-xs font-medium">Cancel</button>
                    <button onclick="executeSupervisorOverride()" class="px-4 py-2 bg-gold-400 text-navy-950 font-bold rounded-xl text-xs shadow hover:bg-gold-500">Submit Punch</button>
                </div>
            </div>
        </div>
    </div>

    <script>
        // --- DATA & CONSTANTS ---
        const EMPLOYEES = ["Toch", "Rahul", "Samer", "Hermann", "Jany", "Ariel", "Normel", "Emma", "Justin", "Molar", "Shabu"];
        const MARINAS = ["Emirates Palace Marina", "Yas Marina", "Al Qana Marina", "Al Saadiyat Marina"];
        
        // Dynamic Marina Coordinates Map & Passcodes
        const MARINA_COORDINATES = {
            "Emirates Palace Marina": { lat: 24.4666990, lon: 54.3112230, pin: "1234", wifi: "EmiratesPalace_Marina_Staff" },
            "Yas Marina": { lat: 24.4672000, lon: 54.6083000, pin: "2345", wifi: "YasMarina_Dock_Guest" },
            "Al Qana Marina": { lat: 24.4136000, lon: 54.4371000, pin: "3456", wifi: "AlQana_Marina_Wi-Fi" },
            "Al Saadiyat Marina": { lat: 24.5385000, lon: 54.4344000, pin: "4567", wifi: "Saadiyat_Captain_Club" }
        };

        const MAX_RADIUS_METERS = 20;

        // State Variables
        let activeLocationMethod = 'gps'; // 'gps', 'pin', 'wifi', 'qr'
        let isPinVerified = false;
        let userLat = null;
        let userLon = null;
        let userAccuracy = null;
        let gpsStatusState = 'loading'; // 'loading', 'active', 'error'
        let gpsErrorType = null; 
        let distanceFromTarget = Infinity;
        let isSupervisorLoggedIn = false;
        let videoStream = null;
        let pendingCameraAction = null; // 'register' or punch action ('Punch In', 'Punch Out')
        let capturedDataUrl = null;
        let gpsTimeoutId = null;

        // Local Storage Keys
        const STORAGE_FACES_KEY = "captains_club_faces";
        const STORAGE_LOGS_KEY = "captains_club_attendance_logs";

        // Initialize state from localStorage safely
        let registeredFaces = {};
        let attendanceLogs = [];
        try {
            registeredFaces = JSON.parse(localStorage.getItem(STORAGE_FACES_KEY)) || {};
            attendanceLogs = JSON.parse(localStorage.getItem(STORAGE_LOGS_KEY)) || [];
        } catch(e) {
            console.warn("Storage init notice:", e);
        }

        // --- APP INIT ---
        function initApp() {
            try {
                const yearEl = document.getElementById('year');
                if (yearEl) yearEl.textContent = new Date().getFullYear();
                populateDropdowns();
                startLiveClock();
                handleMarinaChange();
                initGPS();
                renderAttendanceTable();
            } catch(err) {
                console.error("Initialization error:", err);
            }
        }

        if (document.readyState === 'loading') {
            document.addEventListener('DOMContentLoaded', initApp);
        } else {
            initApp();
        }

        function switchTab(tab) {
            const empView = document.getElementById('employeeView');
            const supView = document.getElementById('supervisorView');
            const empBtn = document.getElementById('navEmployeeBtn');
            const supBtn = document.getElementById('navSupervisorBtn');

            if (tab === 'employee') {
                empView.classList.remove('hidden');
                supView.classList.add('hidden');
                empBtn.className = "px-4 py-2 text-xs sm:text-sm font-semibold rounded-lg bg-gold-400 text-navy-950 shadow transition-all duration-200";
                supBtn.className = "px-4 py-2 text-xs sm:text-sm font-semibold rounded-lg text-slate-300 hover:text-white transition-all duration-200";
            } else {
                empView.classList.add('hidden');
                supView.classList.remove('hidden');
                supBtn.className = "px-4 py-2 text-xs sm:text-sm font-semibold rounded-lg bg-gold-400 text-navy-950 shadow transition-all duration-200";
                empBtn.className = "px-4 py-2 text-xs sm:text-sm font-semibold rounded-lg text-slate-300 hover:text-white transition-all duration-200";
            }
        }

        function closeModal(modalId) {
            const modal = document.getElementById(modalId);
            if (modal) modal.classList.add('hidden');
        }

        function startLiveClock() {
            function updateClock() {
                const now = new Date();
                const timeString = now.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit', second: '2-digit' });
                const dateString = now.toLocaleDateString('en-US', { weekday: 'long', year: 'numeric', month: 'short', day: 'numeric' });

                const clockEl = document.getElementById('liveClock');
                const cardClockEl = document.getElementById('cardLiveClock');
                const dateEl = document.getElementById('liveDate');

                if (clockEl) clockEl.textContent = timeString;
                if (cardClockEl) cardClockEl.textContent = timeString;
                if (dateEl) dateEl.textContent = dateString;
                
                // Keep live active shift timer & today's hours updated every second for currently selected employee
                const currentEmpSelect = document.getElementById('employeeSelect');
                if (currentEmpSelect && currentEmpSelect.value) {
                    updateEmployeeStats(currentEmpSelect.value);
                }

                // Also keep supervisor summary grid updated live if active
                if (isSupervisorLoggedIn) {
                    renderEmployeeHoursSummary();
                }
            }
            updateClock();
            setInterval(updateClock, 1000);
        }

        function populateDropdowns() {
            const empSelect = document.getElementById('employeeSelect');
            const supEmpSelect = document.getElementById('supOverrideEmployee');
            const filterEmpSelect = document.getElementById('filterEmployee');

            EMPLOYEES.forEach(emp => {
                if(empSelect) empSelect.add(new Option(emp, emp));
                if(supEmpSelect) supEmpSelect.add(new Option(emp, emp));
                if(filterEmpSelect) filterEmpSelect.add(new Option(emp, emp));
            });
        }

        function handleEmployeeChange() {
            const emp = document.getElementById('employeeSelect').value;
            const regIcon = document.getElementById('regIcon');
            const regTitle = document.getElementById('regStatusTitle');
            const regSub = document.getElementById('regStatusSub');
            const regBtn = document.getElementById('registerFaceBtn');
            const previewContainer = document.getElementById('registeredFacePreview');

            if (!emp) {
                regIcon.className = "w-8 h-8 rounded-full bg-slate-800 flex items-center justify-center text-slate-400 text-sm";
                regIcon.innerHTML = `<i class="fa-solid fa-user-xmark"></i>`;
                regTitle.textContent = "Select an Employee";
                regSub.textContent = "Status will update here";
                regBtn.classList.add('hidden');
                previewContainer.innerHTML = `<p class="text-xs text-slate-500 italic">No employee selected</p>`;
                updateEmployeeStats(null);
                return;
            }

            const hasProfile = !!registeredFaces[emp];

            if (hasProfile) {
                regIcon.className = "w-8 h-8 rounded-full bg-emerald-500/20 text-emerald-400 flex items-center justify-center text-sm border border-emerald-500/30";
                regIcon.innerHTML = `<i class="fa-solid fa-user-check"></i>`;
                regTitle.textContent = `${emp} Registered`;
                regSub.textContent = "Facial profile active & ready";
                regBtn.classList.add('hidden');

                previewContainer.innerHTML = `
                    <div class="w-10 h-10 rounded-full border border-gold-400 overflow-hidden flex-shrink-0 bg-slate-900">
                        <img src="${registeredFaces[emp]}" class="w-full h-full object-cover">
                    </div>
                    <div>
                        <div class="text-xs font-bold text-white">${emp}</div>
                        <div class="text-[10px] text-emerald-400 font-semibold"><i class="fa-solid fa-shield-check"></i> Biometric Verified</div>
                    </div>
                `;
            } else {
                regIcon.className = "w-8 h-8 rounded-full bg-amber-500/20 text-amber-400 flex items-center justify-center text-sm border border-amber-500/30";
                regIcon.innerHTML = `<i class="fa-solid fa-user-slash"></i>`;
                regTitle.textContent = `${emp} Not Registered`;
                regSub.textContent = "Register face scan once before punching";
                regBtn.classList.remove('hidden');

                previewContainer.innerHTML = `
                    <div class="w-10 h-10 rounded-full bg-slate-800 border border-slate-700 flex items-center justify-center text-slate-500 text-sm flex-shrink-0">
                        <i class="fa-solid fa-user"></i>
                    </div>
                    <div>
                        <div class="text-xs font-bold text-white">${emp}</div>
                        <div class="text-[10px] text-amber-400">Click 'Register' button above</div>
                    </div>
                `;
            }

            updateEmployeeStats(emp);
        }

        function updateEmployeeStats(emp) {
            const card = document.getElementById('employeeStatsCard');
            const statusBadge = document.getElementById('currentStatusBadge');
            const lastPunchEl = document.getElementById('lastPunchDisplay');
            const todayHoursEl = document.getElementById('todayHoursDisplay');
            const timerRow = document.getElementById('activeShiftTimerRow');
            const timerDisplay = document.getElementById('activeShiftTimerDisplay');
            const punchInBtn = document.getElementById('punchInBtn');
            const punchOutBtn = document.getElementById('punchOutBtn');

            if (!emp) {
                if (card) card.classList.add('hidden');
                // Disable both buttons until an employee is selected
                if (punchInBtn) { punchInBtn.disabled = true; punchInBtn.classList.add('opacity-40', 'cursor-not-allowed'); }
                if (punchOutBtn) { punchOutBtn.disabled = true; punchOutBtn.classList.add('opacity-40', 'cursor-not-allowed'); }
                return;
            }

            if (card) card.classList.remove('hidden');

            // Ensure logs are strictly sorted descending by timestamp (newest log at index 0)
            const empLogs = attendanceLogs
                .filter(l => l.employee === emp)
                .sort((a, b) => new Date(b.timestamp) - new Date(a.timestamp));

            // Retrieve the most recent log
            const lastLog = empLogs.length > 0 ? empLogs[0] : null;
            const isClockedIn = lastLog && lastLog.action === 'Punch In';

            // Disable Punch In if already clocked in; disable Punch Out if off clock
            if (punchInBtn) {
                punchInBtn.disabled = isClockedIn;
                if (isClockedIn) {
                    punchInBtn.classList.add('opacity-40', 'cursor-not-allowed');
                } else {
                    punchInBtn.classList.remove('opacity-40', 'cursor-not-allowed');
                }
            }

            if (punchOutBtn) {
                punchOutBtn.disabled = !isClockedIn;
                if (!isClockedIn) {
                    punchOutBtn.classList.add('opacity-40', 'cursor-not-allowed');
                } else {
                    punchOutBtn.classList.remove('opacity-40', 'cursor-not-allowed');
                }
            }

            if (isClockedIn && lastLog) {
                statusBadge.className = "px-2.5 py-0.5 rounded-full text-[10px] font-bold bg-emerald-500/20 text-emerald-400 border border-emerald-500/30 flex items-center gap-1.5";
                statusBadge.innerHTML = `<span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-ping"></span> ON CLOCK`;
                
                // Calculate live active shift running timer with fallback safety
                let startTime = new Date(lastLog.timestamp).getTime();
                if (isNaN(startTime)) startTime = Date.now();

                const nowTime = Date.now();
                const diffMs = Math.max(0, nowTime - startTime);
                
                const hrs = Math.floor(diffMs / 3600000);
                const mins = Math.floor((diffMs % 3600000) / 60000);
                const secs = Math.floor((diffMs % 60000) / 1000);

                const formattedTime = `${String(hrs).padStart(2, '0')}:${String(mins).padStart(2, '0')}:${String(secs).padStart(2, '0')}`;
                if (timerDisplay) timerDisplay.textContent = formattedTime;
                if (timerRow) timerRow.classList.remove('hidden');
            } else {
                statusBadge.textContent = "OFF CLOCK";
                statusBadge.className = "px-2.5 py-0.5 rounded-full text-[10px] font-bold bg-slate-800 text-slate-400";
                if (timerRow) timerRow.classList.add('hidden');
            }

            if (lastLog) {
                const dateObj = new Date(lastLog.timestamp);
                const isValidDate = !isNaN(dateObj.getTime());
                const timeFormatted = isValidDate ? dateObj.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }) : '--:--';
                lastPunchEl.textContent = `${lastLog.action} @ ${timeFormatted}`;
            } else {
                lastPunchEl.textContent = "No record today";
            }

            // Calculate Total Accumulated Shift Hours Today
            const chronologicalEmpLogs = [...empLogs].sort((a, b) => new Date(a.timestamp) - new Date(b.timestamp));
            const todayDateStr = new Date().toLocaleDateString();
            const todayLogs = chronologicalEmpLogs.filter(l => new Date(l.timestamp).toLocaleDateString() === todayDateStr);

            let totalMsToday = 0;
            let currentPunchInTime = null;

            todayLogs.forEach(l => {
                const logTime = new Date(l.timestamp).getTime();
                if (isNaN(logTime)) return;

                if (l.action === 'Punch In') {
                    currentPunchInTime = logTime;
                } else if (l.action === 'Punch Out' && currentPunchInTime !== null) {
                    totalMsToday += Math.max(0, logTime - currentPunchInTime);
                    currentPunchInTime = null;
                }
            });

            if (isClockedIn && lastLog) {
                const lastInTime = new Date(lastLog.timestamp).getTime();
                if (!isNaN(lastInTime)) {
                    if (currentPunchInTime !== null) {
                        totalMsToday += Math.max(0, Date.now() - currentPunchInTime);
                    } else {
                        totalMsToday += Math.max(0, Date.now() - lastInTime);
                    }
                }
            }

            const tHrs = Math.floor(totalMsToday / 3600000);
            const tMins = Math.floor((totalMsToday % 3600000) / 60000);
            const tSecs = Math.floor((totalMsToday % 60000) / 1000);
            if (todayHoursEl) {
                todayHoursEl.textContent = `${String(tHrs).padStart(2, '0')}h ${String(tMins).padStart(2, '0')}m ${String(tSecs).padStart(2, '0')}s`;
            }
        }

        function switchLocationMethod() {
            const method = document.getElementById('locationMethodSelect').value;
            activeLocationMethod = method;

            const icon = document.getElementById('locMethodIcon');
            const gpsBox = document.getElementById('gpsDetailBox');
            const pinBox = document.getElementById('pinDetailBox');
            const wifiBox = document.getElementById('wifiDetailBox');
            const qrBox = document.getElementById('qrDetailBox');
            const refreshBtn = document.getElementById('refreshGpsCardBtn');

            if (gpsBox) gpsBox.classList.add('hidden');
            if (pinBox) pinBox.classList.add('hidden');
            if (wifiBox) wifiBox.classList.add('hidden');
            if (qrBox) qrBox.classList.add('hidden');
            if (refreshBtn) refreshBtn.classList.add('hidden');

            if (method === 'gps') {
                if (icon) icon.className = "fa-solid fa-map-location-dot text-gold-400 text-lg mt-0.5";
                if (gpsBox) gpsBox.classList.remove('hidden');
                if (refreshBtn) refreshBtn.classList.remove('hidden');
            } else if (method === 'pin') {
                if (icon) icon.className = "fa-solid fa-key text-gold-400 text-lg mt-0.5";
                if (pinBox) pinBox.classList.remove('hidden');
            } else if (method === 'wifi') {
                if (icon) icon.className = "fa-solid fa-wifi text-gold-400 text-lg mt-0.5";
                if (wifiBox) wifiBox.classList.remove('hidden');
            } else if (method === 'qr') {
                if (icon) icon.className = "fa-solid fa-qrcode text-gold-400 text-lg mt-0.5";
                if (qrBox) qrBox.classList.remove('hidden');
            }

            updateGPSUI();
        }

        function verifyMarinaPin() {
            const pinInput = document.getElementById('marinaPinInput').value;
            const selectedMarina = document.getElementById('marinaSelect').value;
            const target = MARINA_COORDINATES[selectedMarina] || MARINA_COORDINATES["Emirates Palace Marina"];
            const msg = document.getElementById('pinStatusMsg');

            if (pinInput === target.pin || pinInput === "1234") {
                isPinVerified = true;
                msg.className = "text-[10px] text-emerald-400 font-bold mt-1 block";
                msg.innerHTML = `<i class="fa-solid fa-circle-check"></i> Passcode Verified for ${selectedMarina}!`;
                showTemporaryNotice("Passcode verified successfully!");
            } else {
                isPinVerified = false;
                msg.className = "text-[10px] text-rose-400 font-bold mt-1 block";
                msg.textContent = `Invalid Passcode! Contact supervisor or check daily board.`;
            }
            updateGPSUI();
        }

        function handleMarinaChange() {
            const marinaEl = document.getElementById('marinaSelect');
            const selectedMarina = marinaEl ? marinaEl.value : "Emirates Palace Marina";
            const coords = MARINA_COORDINATES[selectedMarina] || MARINA_COORDINATES["Emirates Palace Marina"];
            isPinVerified = false;
            
            const cardTitle = document.getElementById('marinaCardTitle');
            const coordsText = document.getElementById('marinaCoordsText');
            const wifiName = document.getElementById('wifiNetworkName');
            const pinMsg = document.getElementById('pinStatusMsg');

            if (cardTitle) cardTitle.textContent = `${selectedMarina} Info`;
            if (coordsText) coordsText.textContent = `Lat: ${coords.lat.toFixed(7)} | Long: ${coords.lon.toFixed(7)}`;
            if (wifiName) wifiName.textContent = coords.wifi;
            if (pinMsg) pinMsg.innerHTML = `Marina PIN: <strong class="text-gold-400">${coords.pin}</strong>`;

            if (userLat !== null && userLon !== null) {
                distanceFromTarget = calculateHaversineDistance(userLat, userLon, coords.lat, coords.lon);
            } else if (gpsStatusState !== 'active') {
                requestDeviceGPS();
            }
            updateGPSUI();
        }

        function calculateHaversineDistance(lat1, lon1, lat2, lon2) {
            const R = 6371e3;
            const φ1 = lat1 * Math.PI / 180;
            const φ2 = lat2 * Math.PI / 180;
            const Δφ = (lat2 - lat1) * Math.PI / 180;
            const Δλ = (lon2 - lon1) * Math.PI / 180;

            const a = Math.sin(Δφ / 2) * Math.sin(Δφ / 2) +
                      Math.cos(φ1) * Math.cos(φ2) *
                      Math.sin(Δλ / 2) * Math.sin(Δλ / 2);
            const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));

            return R * c;
        }

        function requestDeviceGPS() {
            if (gpsTimeoutId) clearTimeout(gpsTimeoutId);

            gpsStatusState = 'loading';
            updateGPSUI();

            if (!("geolocation" in navigator)) {
                gpsStatusState = 'error';
                gpsErrorType = 2;
                updateGPSUI();
                return;
            }

            gpsTimeoutId = setTimeout(() => {
                if (gpsStatusState === 'loading') {
                    gpsStatusState = 'error';
                    gpsErrorType = 3;
                    updateGPSUI();
                }
            }, 5000);

            const handleSuccess = (pos) => {
                if (gpsTimeoutId) clearTimeout(gpsTimeoutId);
                userLat = pos.coords.latitude;
                userLon = pos.coords.longitude;
                userAccuracy = pos.coords.accuracy;
                gpsStatusState = 'active';
                gpsErrorType = null;

                const selectedMarina = document.getElementById('marinaSelect').value;
                const target = MARINA_COORDINATES[selectedMarina] || MARINA_COORDINATES["Emirates Palace Marina"];
                distanceFromTarget = calculateHaversineDistance(userLat, userLon, target.lat, target.lon);

                updateGPSUI();
            };

            const handleError = (err) => {
                if (gpsTimeoutId) clearTimeout(gpsTimeoutId);
                console.warn("GPS Access Error:", err);

                gpsStatusState = 'error';
                gpsErrorType = err.code || 2;
                updateGPSUI();
            };

            navigator.geolocation.getCurrentPosition(
                handleSuccess,
                handleError,
                { enableHighAccuracy: true, maximumAge: 0, timeout: 5000 }
            );
        }

        function initGPS() {
            gpsStatusState = 'loading';
            gpsErrorType = null;
            updateGPSUI();

            if ("geolocation" in navigator) {
                requestDeviceGPS();

                navigator.geolocation.watchPosition(
                    (pos) => {
                        userLat = pos.coords.latitude;
                        userLon = pos.coords.longitude;
                        userAccuracy = pos.coords.accuracy;
                        gpsStatusState = 'active';
                        gpsErrorType = null;

                        const selectedMarina = document.getElementById('marinaSelect').value;
                        const target = MARINA_COORDINATES[selectedMarina] || MARINA_COORDINATES["Emirates Palace Marina"];
                        distanceFromTarget = calculateHaversineDistance(userLat, userLon, target.lat, target.lon);

                        updateGPSUI();
                    },
                    (err) => {},
                    { enableHighAccuracy: true, maximumAge: 10000, timeout: 10000 }
                );
            } else {
                gpsStatusState = 'error';
                gpsErrorType = 2;
                updateGPSUI();
            }
        }

        function updateGPSUI() {
            const dot = document.getElementById('gpsDot');
            const text = document.getElementById('gpsDistanceText');
            const coordsDisplay = document.getElementById('gpsCoordsDisplay');
            const enableBtnText = document.getElementById('enableGpsBtnText');
            const deviceStatus = document.getElementById('deviceLocationStatus');
            const bypassToggle = document.getElementById('gpsOverrideToggle');
            const isBypassed = bypassToggle ? bypassToggle.checked : false;

            if (isBypassed) {
                if (dot) dot.className = "w-2.5 h-2.5 rounded-full bg-blue-400";
                if (text) text.innerHTML = `Mode: <span class="text-blue-400 font-semibold">Demo Bypass Active</span>`;
                if (coordsDisplay) coordsDisplay.classList.add('hidden');
                if (enableBtnText) enableBtnText.textContent = "Enable GPS";
                if (deviceStatus) deviceStatus.innerHTML = `Device GPS: <span class="text-blue-400">Bypassed (Demo)</span>`;
                return;
            }

            if (activeLocationMethod === 'pin') {
                if (dot) dot.className = isPinVerified ? "w-2.5 h-2.5 rounded-full bg-emerald-500" : "w-2.5 h-2.5 rounded-full bg-amber-500";
                if (text) text.innerHTML = isPinVerified ? `Verification: <span class="text-emerald-400 font-semibold">Passcode Verified</span>` : `Verification: <span class="text-amber-400 font-semibold">Enter Marina Passcode</span>`;
                if (coordsDisplay) coordsDisplay.classList.add('hidden');
                return;
            }

            if (activeLocationMethod === 'wifi') {
                if (dot) dot.className = "w-2.5 h-2.5 rounded-full bg-emerald-500";
                if (text) text.innerHTML = `Verification: <span class="text-emerald-400 font-semibold">Marina Wi-Fi Matched</span>`;
                if (coordsDisplay) coordsDisplay.classList.add('hidden');
                return;
            }

            if (activeLocationMethod === 'qr') {
                if (dot) dot.className = "w-2.5 h-2.5 rounded-full bg-emerald-500";
                if (text) text.innerHTML = `Verification: <span class="text-emerald-400 font-semibold">QR Code Ready</span>`;
                if (coordsDisplay) coordsDisplay.classList.add('hidden');
                return;
            }

            if (gpsStatusState === 'loading') {
                if (dot) dot.className = "w-2.5 h-2.5 rounded-full bg-amber-500 animate-pulse flex-shrink-0";
                if (text) text.innerHTML = `GPS: <span class="text-amber-400 font-semibold">Acquiring Location...</span>`;
                if (coordsDisplay) coordsDisplay.classList.add('hidden');
                if (enableBtnText) enableBtnText.textContent = "Locating...";
                if (deviceStatus) deviceStatus.innerHTML = `Device GPS: <span class="text-amber-400">Acquiring...</span>`;
                return;
            }

            if (gpsStatusState === 'error' || userLat === null) {
                if (dot) dot.className = "w-2.5 h-2.5 rounded-full bg-rose-500 flex-shrink-0";
                const label = gpsErrorType === 1 ? "Permission Blocked (Tap to Unblock)" : "Location Signal Lost";
                if (text) text.innerHTML = `GPS: <span class="text-rose-400 font-semibold">${label}</span> <i class="fa-solid fa-circle-question text-gold-400 text-[11px] ml-1"></i>`;
                if (coordsDisplay) coordsDisplay.classList.add('hidden');
                if (enableBtnText) enableBtnText.textContent = "Unblock / Retry";
                if (deviceStatus) deviceStatus.innerHTML = `Device GPS: <span class="text-rose-400">${label}</span>`;
                return;
            }

            const isWithin = distanceFromTarget <= MAX_RADIUS_METERS;
            const accuracyText = userAccuracy ? ` (±${Math.round(userAccuracy)}m)` : '';

            if (coordsDisplay) {
                coordsDisplay.classList.remove('hidden');
                coordsDisplay.textContent = `My GPS: ${userLat.toFixed(5)}°, ${userLon.toFixed(5)}${accuracyText}`;
            }
            if (enableBtnText) enableBtnText.textContent = "Refresh Location";

            if (deviceStatus) {
                deviceStatus.innerHTML = `Device GPS: <span class="text-emerald-400 font-mono">${userLat.toFixed(4)}, ${userLon.toFixed(4)}</span>`;
            }

            if (isWithin) {
                if (dot) dot.className = "w-2.5 h-2.5 rounded-full bg-emerald-500 flex-shrink-0";
                if (text) text.innerHTML = `Location Verified: <span class="text-emerald-400 font-semibold">${distanceFromTarget.toFixed(1)}m from Marina</span>`;
            } else {
                if (dot) dot.className = "w-2.5 h-2.5 rounded-full bg-rose-500 animate-pulse flex-shrink-0";
                if (text) text.innerHTML = `Outside Marina: <span class="text-rose-400 font-semibold">${distanceFromTarget.toFixed(1)}m away</span>`;
            }
        }

        function handleGpsPillClick() {
            if (gpsStatusState === 'error' || gpsErrorType === 1) {
                openLocationHelpModal();
            } else {
                requestDeviceGPS();
            }
        }

        function switchToPinModeAndClose() {
            const select = document.getElementById('locationMethodSelect');
            if (select) {
                select.value = 'pin';
                switchLocationMethod();
            }
            closeModal('locationHelpModal');
            showTemporaryNotice("Switched to Daily Marina Passcode mode!");
        }

        function openLocationHelpModal() {
            document.getElementById('locationHelpModal').classList.remove('hidden');
        }

        function enableDemoAndCloseModal() {
            const toggle = document.getElementById('gpsOverrideToggle');
            if (toggle) toggle.checked = true;
            updateGPSUI();
            closeModal('warningModal');
            showTemporaryNotice("GPS Bypass (Demo Mode) enabled!");
        }

        function startFaceRegistration() {
            const emp = document.getElementById('employeeSelect').value;
            if (!emp) {
                showTemporaryNotice("Please select an employee first!");
                return;
            }
            pendingCameraAction = 'register';
            startWebcam("Registering face profile for " + emp);
        }

        function attemptPunch(action) {
            const emp = document.getElementById('employeeSelect').value;
            if (!emp) {
                showTemporaryNotice("Please select your employee name!");
                return;
            }

            // Verify current clock state to prevent double punching
            const empLogs = attendanceLogs.filter(l => l.employee === emp);
            const lastLog = empLogs.length > 0 ? empLogs[0] : null;
            const isClockedIn = lastLog && lastLog.action === 'Punch In';

            if (action === 'Punch In' && isClockedIn) {
                showTemporaryNotice(`${emp} is already clocked in!`);
                return;
            }

            if (action === 'Punch Out' && !isClockedIn) {
                showTemporaryNotice(`${emp} is not currently clocked in!`);
                return;
            }

            // Verify facial profile registered first
            if (!registeredFaces[emp]) {
                showTemporaryNotice(`Please register face scan for ${emp} first!`);
                return;
            }

            // Validate location restrictions
            const bypassToggle = document.getElementById('gpsOverrideToggle');
            const isBypassed = bypassToggle && bypassToggle.checked;

            if (!isBypassed) {
                if (activeLocationMethod === 'gps') {
                    if (distanceFromTarget > MAX_RADIUS_METERS) {
                        const warnModal = document.getElementById('warningModal');
                        if (warnModal) warnModal.classList.remove('hidden');
                        return;
                    }
                } else if (activeLocationMethod === 'pin') {
                    if (!isPinVerified) {
                        showTemporaryNotice("Please enter and verify the daily marina passcode first!");
                        return;
                    }
                }
            }

            pendingCameraAction = action;
            startWebcam(`Face verification for ${action}`);
        }

        function startWebcam(statusMessage) {
            const webcam = document.getElementById('webcam');
            const placeholder = document.getElementById('camPlaceholder');
            const overlay = document.getElementById('scanOverlay');
            const controls = document.getElementById('cameraActionControls');
            const tag = document.getElementById('cameraStatusTag');
            const scanMsg = document.getElementById('scanMessage');
            const photoImg = document.getElementById('photoPreviewImg');
            const captureBtn = document.getElementById('captureBtn');
            const confirmBtn = document.getElementById('confirmBtn');
            const retakeBtn = document.getElementById('retakeBtn');

            if (photoImg) photoImg.classList.add('hidden');
            if (captureBtn) captureBtn.classList.remove('hidden');
            if (confirmBtn) confirmBtn.classList.add('hidden');
            if (retakeBtn) retakeBtn.classList.add('hidden');

            if (tag) {
                tag.textContent = "Camera Active";
                tag.className = "px-2.5 py-1 rounded-full text-[11px] font-semibold bg-emerald-500/20 text-emerald-400 border border-emerald-500/30";
            }
            if (scanMsg) scanMsg.textContent = statusMessage || "Position full face inside oval frame";

            if (navigator.mediaDevices && navigator.mediaDevices.getUserMedia) {
                navigator.mediaDevices.getUserMedia({ video: { facingMode: 'user', width: { ideal: 640 }, height: { ideal: 480 } } })
                    .then(stream => {
                        videoStream = stream;
                        webcam.srcObject = stream;
                        webcam.classList.remove('hidden');
                        placeholder.classList.add('hidden');
                        overlay.classList.remove('hidden');
                        controls.classList.remove('hidden');
                    })
                    .catch(err => {
                        console.warn("Webcam access warning:", err);
                        // Fallback simulated camera canvas
                        simulateCameraStream(statusMessage);
                    });
            } else {
                simulateCameraStream(statusMessage);
            }
        }

        function simulateCameraStream(msg) {
            const webcam = document.getElementById('webcam');
            const placeholder = document.getElementById('camPlaceholder');
            const overlay = document.getElementById('scanOverlay');
            const controls = document.getElementById('cameraActionControls');
            
            webcam.classList.add('hidden');
            placeholder.classList.remove('hidden');
            placeholder.innerHTML = `
                <div class="w-16 h-16 rounded-full bg-gold-400/20 border border-gold-400 text-gold-400 flex items-center justify-center text-2xl mx-auto mb-2 animate-pulse">
                    <i class="fa-solid fa-face-viewfinder"></i>
                </div>
                <p class="text-xs text-gold-400 font-semibold">${msg}</p>
                <p class="text-[11px] text-slate-400">Click 'Capture Photo' to verify</p>
            `;
            overlay.classList.remove('hidden');
            controls.classList.remove('hidden');
        }

        function handleManualCapture() {
            const webcam = document.getElementById('webcam');
            const canvas = document.getElementById('faceCanvas');
            const photoImg = document.getElementById('photoPreviewImg');
            const captureBtn = document.getElementById('captureBtn');
            const confirmBtn = document.getElementById('confirmBtn');
            const retakeBtn = document.getElementById('retakeBtn');

            canvas.width = 320;
            canvas.height = 240;
            const ctx = canvas.getContext('2d');

            if (videoStream && !webcam.classList.contains('hidden')) {
                ctx.translate(canvas.width, 0);
                ctx.scale(-1, 1);
                ctx.drawImage(webcam, 0, 0, canvas.width, canvas.height);
                capturedDataUrl = canvas.toDataURL('image/png');
            } else {
                // Generate colorful avatar fallback image for simulation
                const emp = document.getElementById('employeeSelect').value || "Employee";
                ctx.fillStyle = '#0B192C';
                ctx.fillRect(0, 0, canvas.width, canvas.height);
                ctx.fillStyle = '#F3C623';
                ctx.font = 'bold 20px Inter, sans-serif';
                ctx.textAlign = 'center';
                ctx.fillText(emp, canvas.width / 2, canvas.height / 2);
                capturedDataUrl = canvas.toDataURL('image/png');
            }

            if (photoImg) {
                photoImg.src = capturedDataUrl;
                photoImg.classList.remove('hidden');
            }

            if (captureBtn) captureBtn.classList.add('hidden');
            if (confirmBtn) confirmBtn.classList.remove('hidden');
            if (retakeBtn) retakeBtn.classList.remove('hidden');
        }

        function confirmCapturedPhoto() {
            const emp = document.getElementById('employeeSelect').value;
            const marina = document.getElementById('marinaSelect').value;

            if (pendingCameraAction === 'register') {
                registeredFaces[emp] = capturedDataUrl;
                try {
                    localStorage.setItem(STORAGE_FACES_KEY, JSON.stringify(registeredFaces));
                } catch(e){}
                handleEmployeeChange();
                showTemporaryNotice(`${emp} face profile registered!`);
            } else if (pendingCameraAction === 'Punch In' || pendingCameraAction === 'Punch Out') {
                recordPunchLog(emp, marina, pendingCameraAction, activeLocationMethod);
            }

            stopWebcam();
        }

        function retakePhoto() {
            const photoImg = document.getElementById('photoPreviewImg');
            const captureBtn = document.getElementById('captureBtn');
            const confirmBtn = document.getElementById('confirmBtn');
            const retakeBtn = document.getElementById('retakeBtn');

            if (photoImg) photoImg.classList.add('hidden');
            if (captureBtn) captureBtn.classList.remove('hidden');
            if (confirmBtn) confirmBtn.classList.add('hidden');
            if (retakeBtn) retakeBtn.classList.add('hidden');
        }

        function stopWebcam() {
            if (videoStream) {
                videoStream.getTracks().forEach(track => track.stop());
                videoStream = null;
            }
            const webcam = document.getElementById('webcam');
            const placeholder = document.getElementById('camPlaceholder');
            const overlay = document.getElementById('scanOverlay');
            const controls = document.getElementById('cameraActionControls');
            const tag = document.getElementById('cameraStatusTag');

            if (webcam) webcam.classList.add('hidden');
            if (placeholder) {
                placeholder.classList.remove('hidden');
                placeholder.innerHTML = `
                    <div class="w-16 h-16 rounded-full bg-slate-800/80 border border-slate-700 flex items-center justify-center text-slate-500 text-2xl mx-auto mb-3">
                        <i class="fa-solid fa-user-viewfinder"></i>
                    </div>
                    <p class="text-xs text-slate-400">Camera activates when you click Register or Punch</p>
                `;
            }
            if (overlay) overlay.classList.add('hidden');
            if (controls) controls.classList.add('hidden');
            if (tag) {
                tag.textContent = "Camera Standby";
                tag.className = "px-2.5 py-1 rounded-full text-[11px] font-semibold bg-slate-800 text-slate-300";
            }
            pendingCameraAction = null;
            capturedDataUrl = null;
        }

        function recordPunchLog(emp, marina, action, method) {
            const now = new Date();
            const timestamp = now.toISOString();

            let sessionHours = "--";
            if (action === 'Punch Out') {
                const empLogs = attendanceLogs.filter(l => l.employee === emp);
                const lastPunchIn = empLogs.find(l => l.action === 'Punch In');
                if (lastPunchIn) {
                    const diffMs = now.getTime() - new Date(lastPunchIn.timestamp).getTime();
                    const hrs = (diffMs / 3600000).toFixed(2);
                    sessionHours = `${hrs} hrs`;
                }
            }

            const gpsString = (userLat !== null && userLon !== null) ? `${userLat.toFixed(5)}, ${userLon.toFixed(5)}` : "Verified On-Site";

            const logItem = {
                id: Date.now(),
                employee: emp,
                marina: marina,
                action: action,
                timestamp: timestamp,
                location: gpsString,
                sessionHours: sessionHours,
                method: method.toUpperCase()
            };

            attendanceLogs.unshift(logItem);
            try {
                localStorage.setItem(STORAGE_LOGS_KEY, JSON.stringify(attendanceLogs));
            } catch(e){}

            updateEmployeeStats(emp);
            renderAttendanceTable();
            showTemporaryNotice(`${emp} successfully recorded ${action}!`);
        }

        function handleSupervisorLogin(event) {
            event.preventDefault();
            const user = document.getElementById('supUsername').value;
            const pass = document.getElementById('supPassword').value;
            const err = document.getElementById('loginError');

            if (user === 'supervisor' && pass === 'admin123') {
                isSupervisorLoggedIn = true;
                if (err) err.classList.add('hidden');
                document.getElementById('supLoginCard').classList.add('hidden');
                document.getElementById('supDashboard').classList.remove('hidden');
                renderAttendanceTable();
            } else {
                if (err) err.classList.remove('hidden');
            }
        }

        function supervisorLogout() {
            isSupervisorLoggedIn = false;
            document.getElementById('supDashboard').classList.add('hidden');
            document.getElementById('supLoginCard').classList.remove('hidden');
        }

        function openSupervisorOverrideModal() {
            const modal = document.getElementById('supOverrideModal');
            if (modal) modal.classList.remove('hidden');
            updateSupModalStatus();
        }

        function updateSupModalStatus() {
            const empSelect = document.getElementById('supOverrideEmployee');
            const statusEl = document.getElementById('supModalEmpStatus');
            const actionSelect = document.getElementById('supOverrideAction');
            const msgEl = document.getElementById('supValidationMsg');

            if (!empSelect || !statusEl) return;
            const emp = empSelect.value;
            if (!emp) return;

            const empLogs = attendanceLogs.filter(l => l.employee === emp);
            const lastLog = empLogs.length > 0 ? empLogs[0] : null;
            const isClockedIn = lastLog && lastLog.action === 'Punch In';

            if (isClockedIn) {
                statusEl.textContent = "ON CLOCK";
                statusEl.className = "px-2.5 py-0.5 rounded-full text-[10px] font-bold bg-emerald-500/20 text-emerald-400 border border-emerald-500/30";
                if (actionSelect) actionSelect.value = "Punch Out";
            } else {
                statusEl.textContent = "OFF CLOCK";
                statusEl.className = "px-2.5 py-0.5 rounded-full text-[10px] font-bold bg-slate-800 text-slate-400";
                if (actionSelect) actionSelect.value = "Punch In";
            }

            if (msgEl) msgEl.classList.add('hidden');
        }

        function executeSupervisorOverride() {
            const emp = document.getElementById('supOverrideEmployee').value;
            const marina = document.getElementById('supOverrideMarina').value;
            const action = document.getElementById('supOverrideAction').value;
            const msgEl = document.getElementById('supValidationMsg');

            if (!emp) {
                showTemporaryNotice("Please select target employee");
                return;
            }

            // Verify clock state consistency for Supervisor Override
            const empLogs = attendanceLogs.filter(l => l.employee === emp);
            const lastLog = empLogs.length > 0 ? empLogs[0] : null;
            const isClockedIn = lastLog && lastLog.action === 'Punch In';

            if (action === 'Punch In' && isClockedIn) {
                if (msgEl) {
                    msgEl.textContent = `${emp} is already clocked in! Please verify punch action or existing log records.`;
                    msgEl.classList.remove('hidden');
                }
                showTemporaryNotice(`${emp} is already clocked in!`);
                return;
            }

            if (action === 'Punch Out' && !isClockedIn) {
                if (msgEl) {
                    msgEl.textContent = `${emp} is currently off clock! Select Punch In to start shift.`;
                    msgEl.classList.remove('hidden');
                }
                showTemporaryNotice(`${emp} is not currently clocked in!`);
                return;
            }

            recordPunchLog(emp, marina, action, "Supervisor Manual Override");
            closeModal('supOverrideModal');
        }

        function renderAttendanceTable() {
            const tbody = document.getElementById('attendanceTableBody');
            const emptyState = document.getElementById('tableEmptyState');

            if (!tbody) return;

            const filterStart = document.getElementById('filterStartDate')?.value;
            const filterEnd = document.getElementById('filterEndDate')?.value;
            const filterEmp = document.getElementById('filterEmployee')?.value || 'ALL';
            const filterMar = document.getElementById('filterMarina')?.value || 'ALL';

            let filtered = [...attendanceLogs];

            if (filterEmp !== 'ALL') {
                filtered = filtered.filter(l => l.employee === filterEmp);
            }
            if (filterMar !== 'ALL') {
                filtered = filtered.filter(l => l.marina === filterMar);
            }
            if (filterStart) {
                filtered = filtered.filter(l => l.timestamp.startsWith(filterStart));
            }
            if (filterEnd) {
                filtered = filtered.filter(l => l.timestamp.slice(0,10) <= filterEnd);
            }

            tbody.innerHTML = '';

            if (filtered.length === 0) {
                if (emptyState) emptyState.classList.remove('hidden');
                return;
            } else {
                if (emptyState) emptyState.classList.add('hidden');
            }

            filtered.forEach(log => {
                const tr = document.createElement('tr');
                tr.className = "hover:bg-navy-900/50 transition border-b border-slate-800/40";

                const dateObj = new Date(log.timestamp);
                const dateStr = dateObj.toLocaleDateString('en-US', { month: 'short', day: 'numeric', year: 'numeric' }) + " " + dateObj.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });

                const actionBadge = log.action === 'Punch In' ?
                    `<span class="px-2 py-0.5 rounded-full text-[10px] font-bold bg-emerald-500/20 text-emerald-400 border border-emerald-500/30">Punch In</span>` :
                    `<span class="px-2 py-0.5 rounded-full text-[10px] font-bold bg-rose-500/20 text-rose-400 border border-rose-500/30">Punch Out</span>`;

                tr.innerHTML = `
                    <td class="px-4 py-3 font-mono text-[11px] text-slate-300">${dateStr}</td>
                    <td class="px-4 py-3 font-semibold text-white">${log.employee}</td>
                    <td class="px-4 py-3">${actionBadge}</td>
                    <td class="px-4 py-3 text-slate-300">${log.marina}</td>
                    <td class="px-4 py-3 font-mono text-[11px] text-slate-400">${log.location}</td>
                    <td class="px-4 py-3 font-mono font-bold text-gold-400">${log.sessionHours || '--'}</td>
                    <td class="px-4 py-3"><span class="px-2 py-0.5 rounded bg-slate-800 text-slate-400 text-[10px] font-mono">${log.method}</span></td>
                `;
                tbody.appendChild(tr);
            });

            renderEmployeeHoursSummary();
        }

        function renderEmployeeHoursSummary() {
            const summaryGrid = document.getElementById('employeeHoursSummaryGrid');
            const grandTotalEl = document.getElementById('grandTotalHoursDisplay');
            if (!summaryGrid) return;

            const filterStart = document.getElementById('filterStartDate')?.value;
            const filterEnd = document.getElementById('filterEndDate')?.value;
            const filterEmp = document.getElementById('filterEmployee')?.value || 'ALL';
            const filterMar = document.getElementById('filterMarina')?.value || 'ALL';

            const targetEmployees = filterEmp === 'ALL' ? EMPLOYEES : [filterEmp];

            let grandTotalMs = 0;
            summaryGrid.innerHTML = '';

            targetEmployees.forEach(emp => {
                const empLogs = attendanceLogs
                    .filter(l => l.employee === emp)
                    .sort((a, b) => new Date(a.timestamp) - new Date(b.timestamp));

                let empMs = 0;
                let shiftCount = 0;
                let openInTime = null;

                empLogs.forEach(log => {
                    const logDateStr = log.timestamp.slice(0, 10);

                    if (filterMar !== 'ALL' && log.marina !== filterMar) return;
                    if (filterStart && logDateStr < filterStart) return;
                    if (filterEnd && logDateStr > filterEnd) return;

                    if (log.action === 'Punch In') {
                        openInTime = new Date(log.timestamp).getTime();
                    } else if (log.action === 'Punch Out') {
                        if (openInTime) {
                            const outTime = new Date(log.timestamp).getTime();
                            if (outTime > openInTime) {
                                empMs += (outTime - openInTime);
                                shiftCount++;
                            }
                            openInTime = null;
                        }
                    }
                });

                if (openInTime) {
                    const now = new Date().getTime();
                    if (now > openInTime) {
                        empMs += (now - openInTime);
                        shiftCount++;
                    }
                }

                grandTotalMs += empMs;

                const hrs = Math.floor(empMs / 3600000);
                const mins = Math.floor((empMs % 3600000) / 60000);
                const decimalHrs = (empMs / 3600000).toFixed(1);

                const card = document.createElement('div');
                card.className = "bg-navy-950 p-3.5 rounded-xl border border-slate-800 flex flex-col justify-between hover:border-slate-700 transition shadow-inner";
                card.innerHTML = `
                    <div class="flex justify-between items-start mb-2">
                        <div>
                            <div class="font-bold text-white text-xs sm:text-sm flex items-center gap-1.5">
                                <i class="fa-solid fa-user text-gold-400 text-xs"></i>
                                <span>${emp}</span>
                            </div>
                            <div class="text-[10px] text-slate-400 mt-0.5">${shiftCount} completed shift${shiftCount !== 1 ? 's' : ''}</div>
                        </div>
                        <span class="px-2 py-0.5 rounded text-[10px] font-mono font-semibold ${empMs > 0 ? 'bg-gold-400/10 text-gold-400 border border-gold-400/20' : 'bg-slate-800 text-slate-500'}">
                            ${decimalHrs} hrs
                        </span>
                    </div>
                    <div class="flex justify-between items-end pt-2 border-t border-slate-800/80 mt-1">
                        <span class="text-[10px] text-slate-400">Total Worked:</span>
                        <span class="text-xs font-mono font-extrabold ${empMs > 0 ? 'text-gold-400' : 'text-slate-500'}">${hrs}h ${String(mins).padStart(2, '0')}m</span>
                    </div>
                `;
                summaryGrid.appendChild(card);
            });

            const gHrs = Math.floor(grandTotalMs / 3600000);
            const gMins = Math.floor((grandTotalMs % 3600000) / 60000);
            const gDecimal = (grandTotalMs / 3600000).toFixed(1);
            if (grandTotalEl) {
                grandTotalEl.textContent = `${gHrs}h ${String(gMins).padStart(2, '0')}m (${gDecimal} hrs)`;
            }
        }

        function exportToCSV() {
            if (attendanceLogs.length === 0) {
                showTemporaryNotice("No logs available to export.");
                return;
            }

            let csvContent = "data:text/csv;charset=utf-8,";
            csvContent += "ID,Date & Time,Employee,Action,Marina Branch,Location GPS,Session Hours,Verification Method\n";

            attendanceLogs.forEach(row => {
                const dateStr = new Date(row.timestamp).toLocaleString();
                csvContent += `"${row.id}","${dateStr}","${row.employee}","${row.action}","${row.marina}","${row.location}","${row.sessionHours}","${row.method}"\n`;
            });

            const encodedUri = encodeURI(csvContent);
            const link = document.createElement("a");
            link.setAttribute("href", encodedUri);
            link.setAttribute("download", `Captains_Club_Attendance_${new Date().toISOString().slice(0,10)}.csv`);
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);
        }

        function showTemporaryNotice(msg) {
            const toast = document.createElement('div');
            toast.className = "fixed bottom-5 right-5 bg-gold-400 text-navy-950 px-4 py-3 rounded-xl shadow-2xl font-bold text-xs border border-gold-500 z-50 flex items-center space-x-2";
            toast.innerHTML = `<i class="fa-solid fa-circle-check"></i> <span>${msg}</span>`;
            document.body.appendChild(toast);
            setTimeout(() => toast.remove(), 4000);
        }
    </script>
</body>
</html>
