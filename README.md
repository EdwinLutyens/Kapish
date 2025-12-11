# Kapish
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Git Lab Project</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>
        <h1>Welcome to Git Practice Lab</h1>
        <p>Learning version control with Git and GitHub</p>
    </header>

   <main>
        <section id="git-info">
            <h2>Git Commands Practiced</h2>
            <ul>
                <li>git init</li>
                <li>git add</li>
                <li>git commit</li>
                <li>git branch</li>
                <li>git merge</li>
                <li>git push</li>
            </ul>
        </section>

   <section id="interactive">
            <h2>Interactive Demo</h2>
            <button id="colorButton">Change Background Color</button>
            <button id="textButton">Add New Item</button>
            <div id="output"></div>
        </section>
    </main>

   <footer>
        <p>Created for Lab Experiment 5 - Git Version Control</p>
        <p id="timestamp"></p>
    </footer>
    * {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Arial', sans-serif;
}

body {
    background-color: #f5f5f5;
    color: #333;
    line-height: 1.6;
    padding: 20px;
    max-width: 800px;
    margin: 0 auto;
}

header {
    text-align: center;
    padding: 30px 0;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    border-radius: 10px;
    margin-bottom: 30px;
}

header h1 {
    font-size: 2.5rem;
    margin-bottom: 10px;
}

header p {
    font-size: 1.1rem;
    opacity: 0.9;
}

main section {
    background: white;
    padding: 25px;
    margin-bottom: 20px;
    border-radius: 8px;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

h2 {
    color: #667eea;
    border-bottom: 2px solid #eee;
    padding-bottom: 10px;
    margin-bottom: 20px;
}

ul {
    list-style-type: none;
    padding-left: 20px;
}

ul li {
    padding: 8px 0;
    border-bottom: 1px dotted #ddd;
}

ul li:before {
    content: "✓ ";
    color: #4CAF50;
    font-weight: bold;
}

button {
    background-color: #667eea;
    color: white;
    border: none;
    padding: 12px 20px;
    margin: 10px 5px;
    border-radius: 5px;
    cursor: pointer;
    font-size: 16px;
    transition: background-color 0.3s;
}

button:hover {
    background-color: #764ba2;
}

#output {
    margin-top: 20px;
    padding: 15px;
    background-color: #f8f9fa;
    border-left: 4px solid #667eea;
    border-radius: 4px;
}

footer {
    text-align: center;
    padding: 20px;
    margin-top: 40px;
    color: #666;
    font-size: 0.9rem;
    border-top: 1px solid #ddd;
}

#timestamp {
    font-style: italic;
    color: #888;
}
// DOM Elements
const colorButton = document.getElementById('colorButton');
const textButton = document.getElementById('textButton');
const outputDiv = document.getElementById('output');
const timestamp = document.getElementById('timestamp');
const gitList = document.querySelector('ul');

// Colors for background change
const colors = ['#f5f5f5', '#e3f2fd', '#f3e5f5', '#e8f5e9', '#fff3e0'];
let colorIndex = 0;

// Git commands array
const gitCommands = [
    'git init',
    'git add .',
    'git commit -m "message"',
    'git status',
    'git log',
    'git branch',
    'git checkout -b new-feature',
    'git merge',
    'git push origin main',
    'git pull origin main'
];

// Set current date and time
function updateTimestamp() {
    const now = new Date();
    timestamp.textContent = `Last updated: ${now.toLocaleString()}`;
}

// Change background color
colorButton.addEventListener('click', () => {
    document.body.style.backgroundColor = colors[colorIndex];
    colorIndex = (colorIndex + 1) % colors.length;
    
    outputDiv.innerHTML = `<p>Background color changed to: ${colors[colorIndex]}</p>`;
    updateTimestamp();
});

// Add new Git command to list
textButton.addEventListener('click', () => {
    const randomCommand = gitCommands[Math.floor(Math.random() * gitCommands.length)];
    const newItem = document.createElement('li');
    newItem.textContent = randomCommand;
    gitList.appendChild(newItem);
    
    outputDiv.innerHTML = `<p>Added new Git command: <code>${randomCommand}</code></p>`;
    updateTimestamp();
});

// Initialize
updateTimestamp();
outputDiv.innerHTML = '<p>Click the buttons to interact with the page!</p>';

// Add some initial Git commands to the list
gitCommands.slice(0, 6).forEach(command => {
    const item = document.createElement('li');
    item.textContent = command;
    gitList.appendChild(item);
});
    <script src="script.js"></script>
</body>
</html>
