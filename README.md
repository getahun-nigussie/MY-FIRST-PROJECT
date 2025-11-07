<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GitHub Profile - CS Student |Web & AI Enthusiast</title>
    <style>
        /* CSS Styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: #333;
            line-height: 1.6;
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 800px;
            margin: 0 auto;
            background: white;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #24292e 0%, #3f4c5a 100%);
            color: white;
            padding: 30px;
            text-align: center;
            position: relative;
        }

        .profile-container {
            position: relative;
            display: inline-block;
            margin-bottom: 15px;
        }

        .profile-frame {
            width: 140px;
            height: 140px;
            border-radius: 50%;
            padding: 8px;
            background: linear-gradient(135deg, #667eea, #764ba2, #58a6ff, #3d8eff);
            animation: frameRotate 4s linear infinite;
            display: inline-block;
        }

        .profile-pic {
            width: 100%;
            height: 100%;
            border-radius: 50%;
            border: 3px solid white;
            object-fit: cover;
            transition: transform 0.3s ease;
            /* Counter-rotate the photo to keep it upright */
            animation: photoCounterRotate 4s linear infinite;
        }

        .color-overlay {
            position: absolute;
            top: 8px;
            left: 8px;
            width: 124px;
            height: 124px;
            border-radius: 50%;
            background: linear-gradient(45deg, 
                rgba(102, 126, 234, 0.3), 
                rgba(118, 75, 162, 0.3), 
                rgba(88, 166, 255, 0.3), 
                rgba(61, 142, 255, 0.3));
            mix-blend-mode: overlay;
            animation: colorShift 3s ease-in-out infinite alternate;
            pointer-events: none;
            /* Counter-rotate the overlay to keep it aligned with photo */
            animation: colorShift 3s ease-in-out infinite alternate, photoCounterRotate 4s linear infinite;
        }

        @keyframes frameRotate {
            from {
                transform: rotate(0deg);
            }
            to {
                transform: rotate(360deg);
            }
        }

        @keyframes photoCounterRotate {
            from {
                transform: rotate(0deg);
            }
            to {
                transform: rotate(-360deg);
            }
        }

        @keyframes colorShift {
            0% {
                background: linear-gradient(45deg, 
                    rgba(102, 126, 234, 0.4), 
                    rgba(118, 75, 162, 0.2));
            }
            50% {
                background: linear-gradient(135deg, 
                    rgba(88, 166, 255, 0.3), 
                    rgba(61, 142, 255, 0.4));
            }
            100% {
                background: linear-gradient(225deg, 
                    rgba(102, 126, 234, 0.2), 
                    rgba(118, 75, 162, 0.4));
            }
        }

        .name {
            font-size: 28px;
            margin-bottom: 5px;
            margin-top: 10px;
        }

        .title {
            font-size: 18px;
            color: #58a6ff;
            margin-bottom: 5px;
        }

        .university {
            font-size: 16px;
            color: #ccc;
            margin-bottom: 10px;
            font-style: italic;
        }

        .skills {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 10px;
            margin-top: 15px;
        }

        .skill-tag {
            background: #58a6ff;
            color: white;
            padding: 5px 12px;
            border-radius: 20px;
            font-size: 14px;
        }

        .content {
            padding: 30px;
        }

        .section {
            margin-bottom: 25px;
        }

        .section h2 {
            color: #24292e;
            border-bottom: 2px solid #58a6ff;
            padding-bottom: 8px;
            margin-bottom: 15px;
        }

        .project {
            background: #f6f8fa;
            padding: 15px;
            border-radius: 8px;
            margin-bottom: 15px;
            border-left: 4px solid #58a6ff;
        }

        .project h3 {
            color: #24292e;
            margin-bottom: 8px;
        }

        .stats {
            display: flex;
            justify-content: space-around;
            text-align: center;
            margin: 20px 0;
        }

        .stat-item {
            padding: 15px;
        }

        .stat-number {
            font-size: 24px;
            font-weight: bold;
            color: #58a6ff;
        }

        .stat-label {
            font-size: 14px;
            color: #666;
        }

        .btn {
            background: #58a6ff;
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
            transition: background 0.3s;
            margin: 5px;
        }

        .btn:hover {
            background: #3d8eff;
        }

        .footer {
            text-align: center;
            padding: 20px;
            background: #f6f8fa;
            color: #666;
        }

        /* Dark mode styles */
        body.dark-mode {
            background: linear-gradient(135deg, #0d1117 0%, #161b22 100%);
        }

        body.dark-mode .container {
            background: #0d1117;
            color: #c9d1d9;
        }

        body.dark-mode .header {
            background: linear-gradient(135deg, #0d1117 0%, #161b22 100%);
        }

        body.dark-mode .section h2 {
            color: #58a6ff;
        }

        body.dark-mode .project {
            background: #161b22;
        }

        .photo-controls {
            margin-top: 15px;
        }

        .control-btn {
            background: rgba(255,255,255,0.2);
            color: white;
            border: 1px solid rgba(255,255,255,0.3);
            padding: 5px 10px;
            border-radius: 15px;
            cursor: pointer;
            font-size: 12px;
            margin: 0 2px;
            transition: all 0.3s;
        }

        .control-btn:hover {
            background: rgba(255,255,255,0.3);
        }

        .upload-info {
            margin-top: 8px;
            font-size: 11px;
            color: #ccc;
            font-style: italic;
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- Header Section -->
        <div class="header">
            <div class="profile-container">
                <div class="profile-frame">
                    <img src="" alt="Profile Photo" class="profile-pic" id="profile-pic">
                    <div class="color-overlay"></div>
                </div>
            </div>
            <h1 class="name">Getahun Nigussie</h1>
            <p class="title">3rd Year CS Student | Web & AI Developer</p>
            <p class="university">Gondar University</p>
            
            <!-- Photo Controls -->
            <div class="photo-controls">
                <button class="control-btn" id="upload-btn">Upload Photo</button>
                <button class="control-btn" id="toggle-rotation-btn">Pause Rotation</button>
            </div>
            <div class="upload-info">Click "Upload Photo" to use your local photo</div>

            <div class="skills">
                <span class="skill-tag">HTML</span>
                <span class="skill-tag">CSS</span>
                <span class="skill-tag">JavaScript</span>
                <span class="skill-tag">Java</span>
                <span class="skill-tag">AI</span>
            </div>
        </div>

        <!-- Content Section -->
        <div class="content">
            <!-- Stats Section -->
            <div class="stats">
                <div class="stat-item">
                    <div class="stat-number" id="repo-count">8</div>
                    <div class="stat-label">Repositories</div>
                </div>
                <div class="stat-item">
                    <div class="stat-number" id="project-count">12</div>
                    <div class="stat-label">Projects</div>
                </div>
                <div class="stat-item">
                    <div class="stat-number" id="commit-count">156</div>
                    <div class="stat-label">Commits</div>
                </div>
            </div>

            <!-- About Section -->
            <div class="section">
                <h2>About Me</h2>
                <p id="about-text">I am a 3rd year Computer Science student at Gondar University, passionate about web development and artificial intelligence. Currently learning and building projects with HTML, CSS, JavaScript, and Java while exploring the fascinating world of AI and machine learning.</p>
            </div>

            <!-- Projects Section -->
            <div class="section">
                <h2>Featured Projects</h2>
                <div class="project">
                    <h3>Personal Portfolio Website</h3>
                    <p>Responsive website built with HTML, CSS, and JavaScript featuring dark mode toggle and smooth animations.</p>
                </div>
                <div class="project">
                    <h3>Task Management App</h3>
                    <p>JavaScript application with local storage for managing daily tasks and projects.</p>
                </div>
                <div class="project">
                    <h3>AI Learning Projects</h3>
                    <p>Exploring machine learning concepts and building simple AI models.</p>
                </div>
            </div>

            <!-- Interactive Section -->
            <div class="section">
                <h2>Let's Connect</h2>
                <p>Check out my GitHub profile for more projects and contributions!</p>
                <button class="btn" id="github-btn">Visit My GitHub</button>
                <button class="btn" id="theme-btn">Toggle Dark Mode</button>
            </div>
        </div>

        <!-- Footer -->
        <div class="footer">
            <p>&copy; 2025 Getahun Nigussie. All rights reserved.</p>
        </div>
    </div>

    <script>
        // JavaScript functionality
        document.addEventListener('DOMContentLoaded', function() {
            // Get elements
            const themeBtn = document.getElementById('theme-btn');
            const githubBtn = document.getElementById('github-btn');
            const repoCount = document.getElementById('repo-count');
            const projectCount = document.getElementById('project-count');
            const commitCount = document.getElementById('commit-count');
            const aboutText = document.getElementById('about-text');
            const profilePic = document.getElementById('profile-pic');
            const uploadBtn = document.getElementById('upload-btn');
            const toggleRotationBtn = document.getElementById('toggle-rotation-btn');
            const profileFrame = document.querySelector('.profile-frame');
            const colorOverlay = document.querySelector('.color-overlay');

            let isRotating = true;

            // Create hidden file input
            const fileInput = document.createElement('input');
            fileInput.type = 'file';
            fileInput.accept = 'image/*';
            fileInput.style.display = 'none';

            // Dark Mode Toggle
            themeBtn.addEventListener('click', function() {
                document.body.classList.toggle('dark-mode');
                themeBtn.textContent = document.body.classList.contains('dark-mode') 
                    ? 'Toggle Light Mode' 
                    : 'Toggle Dark Mode';
            });

            // GitHub Button
            githubBtn.addEventListener('click', function() {
                window.open('https://github.com/getahun-nigussie', '_blank');
            });

            // Upload Photo
            uploadBtn.addEventListener('click', function() {
                fileInput.click();
            });

            // Handle file selection
            fileInput.addEventListener('change', function(event) {
                const file = event.target.files[0];
                if (file) {
                    const reader = new FileReader();
                    reader.onload = function(e) {
                        profilePic.src = e.target.result;
                        profilePic.alt = 'My Profile Photo';
                    };
                    reader.readAsDataURL(file);
                }
            });

            // Toggle Rotation
            toggleRotationBtn.addEventListener('click', function() {
                if (isRotating) {
                    // Pause all rotations
                    profileFrame.style.animationPlayState = 'paused';
                    profilePic.style.animationPlayState = 'paused';
                    colorOverlay.style.animationPlayState = 'paused';
                    toggleRotationBtn.textContent = 'Resume Rotation';
                } else {
                    // Resume all rotations
                    profileFrame.style.animationPlayState = 'running';
                    profilePic.style.animationPlayState = 'running';
                    colorOverlay.style.animationPlayState = 'running';
                    toggleRotationBtn.textContent = 'Pause Rotation';
                }
                isRotating = !isRotating;
            });

            // Hover effect for profile pic
            profilePic.addEventListener('mouseover', function() {
                this.style.transform = 'scale(1.05)';
            });

            profilePic.addEventListener('mouseout', function() {
                this.style.transform = 'scale(1)';
            });

            // Animated counter for stats
            function animateCounter(element, target) {
                let current = 0;
                const increment = target / 50;
                const timer = setInterval(() => {
                    current += increment;
                    if (current >= target) {
                        current = target;
                        clearInterval(timer);
                    }
                    element.textContent = Math.floor(current);
                }, 30);
            }

            // Start animations
            setTimeout(() => {
                animateCounter(repoCount, 8);
                animateCounter(projectCount, 12);
                animateCounter(commitCount, 156);
            }, 500);

            // Change about text on click
            aboutText.addEventListener('click', function() {
                const texts = [
                    "I am a 3rd year Computer Science student at Gondar University, passionate about web development and artificial intelligence.",
                    "Currently learning HTML, CSS, JavaScript, and Java at Gondar University while exploring AI technologies.",
                    "As a 3rd year CS student at Gondar University,In the future I'm building innovative solutions at the intersection of web technologies and AI.",
                    "Proud Ethiopian developer and Gondar University student creating solutions for local and global challenges!",
                    "3rd year Computer Science student at Gondar University, open to collaboration on interesting projects and learning opportunities!"
                ];
                const currentText = this.textContent;
                let newText;
                do {
                    newText = texts[Math.floor(Math.random() * texts.length)];
                } while (newText === currentText && texts.length > 1);
                
                this.textContent = newText;
            });

            // Add default placeholder if no image loaded
            if (!profilePic.src) {
                profilePic.src = 'C:\Users\Student.DESKTOP-083SK8O\Pictures'
                }
        });
    </script>
</body>
</html>
