`                         

                               <<<<<<<<<<<<< ############# WELCOME TO THE DIPEOSEV########### >>>>>>>>>>>>>>


### ****Welcome to the DIPEOSEV wiki!## ### ## # **![alt](url)**
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Smart Programming Education Platform</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      background: #f5f7fa;
      color: #333;
    }
    header {
      background-color: #283593;
      color: white;
      padding: 20px;
      text-align: center;
    }
    main {
      max-width: 900px;
      margin: 20px auto;
      padding: 0 15px;
    }
    section {
      background: white;
      margin-bottom: 25px;
      padding: 20px;
      border-radius: 6px;
      box-shadow: 0 2px 8px #ccc;
    }
    h2 {
      color: #283593;
    }
    textarea {
      width: 100%;
      height: 200px;
      font-family: monospace;
      font-size: 14px;
      padding: 10px;
      border: 1px solid #ccc;
      border-radius: 4px;
      resize: vertical;
    }
    button {
      background: #283593;
      color: white;
      border: none;
      padding: 10px 20px;
      margin-top: 10px;
      font-size: 16px;
      border-radius: 4px;
      cursor: pointer;
    }
    button:hover {
      background: #3949ab;
    }
    #output {
      background: #eee;
      padding: 10px;
      margin-top: 15px;
      min-height: 100px;
      white-space: pre-wrap;
      border-radius: 4px;
      font-family: monospace;
    }
    footer {
      text-align: center;
      padding: 15px;
      font-size: 14px;
      color: #666;
    }
    a {
      color: #283593;
      text-decoration: none;
    }
    a:hover {
      text-decoration: underline;
    }
  </style>
</head>
<body>

  <header>
    <h1>Smart Programming Education Platform</h1>
    <p>Learn to code and debug with AI-powered assistance</p>
  </header>

  <main>
    <section id="lesson">
      <h2>Lesson: Hello World in JavaScript</h2>
      <p>Write a simple program to display 'Hello, World!' in the output below.</p>
    </section>

    <section id="code-editor">
      <h2>Code Editor</h2>
      <textarea id="code" spellcheck="false">
// Write your JavaScript code here
console.log('Hello, World!');
      </textarea>
      <br />
      <button onclick="runCode()">Run Code</button>
      <div id="output" aria-live="polite"></div>
    </section>

    <section id="debug-help">
      <h2>Debugging Help</h2>
      <p>If your code has errors, they will be shown here with explanations to help you understand and fix them.</p>
    </section>

    <section id="community">
      <h2>Community & Support</h2>
      <p>Join our <a href="#" target="_blank" rel="noopener noreferrer">discussion forum</a> to share tips, ask questions, and get help from peers and mentors.</p>
    </section>
  </main>

  <footer>
    &copy; 2025 Smart Programming Education Platform. All rights reserved.
  </footer>

  <script>
    function runCode() {
      const code = document.getElementById('code').value;
      const outputDiv = document.getElementById('output');
      outputDiv.textContent = '';
      try {
        // Capture console.log output
        const consoleLog = [];
        const originalConsoleLog = console.log;
        console.log = msg => consoleLog.push(msg);

        // Run the code
        new Function(code)();

        // Restore console.log
        console.log = originalConsoleLog;

        outputDiv.textContent = consoleLog.join('\\n') || 'Code executed successfully with no output.';
      } catch (e) {
        outputDiv.textContent = 'Error: ' + e.message;
      }
    }
  </script>

</body>
</html>
# 1. * 