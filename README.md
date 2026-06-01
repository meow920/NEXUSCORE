<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>NEXUS CORE | ULTRA LUA OBFUSCATOR</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;14..32,500;14..32,700&family=Fira+Code:wght@400;500&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            min-height: 100vh;
            background: radial-gradient(circle at 20% 30%, #050a15, #000000);
            font-family: 'Inter', monospace;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 1.8rem;
            position: relative;
        }
        body::before {
            content: "";
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image: linear-gradient(0deg, rgba(0,255,255,0.02) 1px, transparent 1px),
                              linear-gradient(90deg, rgba(255,0,255,0.02) 1px, transparent 1px);
            background-size: 35px 35px;
            pointer-events: none;
        }
        .container {
            position: relative;
            z-index: 10;
            width: 100%;
            max-width: 1500px;
            background: rgba(8, 14, 28, 0.75);
            backdrop-filter: blur(14px);
            border-radius: 2rem;
            border: 1px solid rgba(0, 230, 255, 0.45);
            box-shadow: 0 20px 40px rgba(0,0,0,0.6);
            padding: 2rem;
        }
        .title {
            text-align: center;
            margin-bottom: 2rem;
        }
        .glow {
            font-size: 2.8rem;
            font-weight: 800;
            background: linear-gradient(135deg, #aaffff, #7a4aff, #ff44aa);
            background-clip: text;
            -webkit-background-clip: text;
            color: transparent;
            letter-spacing: -0.01em;
        }
        .sub {
            color: #8ab3ff;
            font-size: 0.75rem;
            border-top: 1px solid rgba(0,255,255,0.3);
            display: inline-block;
            padding-top: 0.4rem;
            margin-top: 0.3rem;
        }
        .card {
            background: rgba(0, 6, 18, 0.6);
            border-radius: 1.5rem;
            border: 1px solid #2f6f8f;
            padding: 1.5rem;
            margin-bottom: 1.8rem;
        }
        .label {
            color: #b4f0ff;
            font-weight: 600;
            margin-bottom: 0.8rem;
            letter-spacing: 0.5px;
            font-size: 0.9rem;
        }
        textarea {
            width: 100%;
            background: #010b16;
            border: 1px solid #2c5980;
            border-radius: 1.2rem;
            padding: 1.2rem;
            font-family: 'Fira Code', monospace;
            font-size: 0.85rem;
            color: #eef5ff;
            resize: vertical;
            outline: none;
            transition: 0.2s;
        }
        textarea:focus {
            border-color: #0cf;
            box-shadow: 0 0 10px rgba(0,204,255,0.3);
        }
        .btn-group {
            display: flex;
            justify-content: center;
            gap: 1.2rem;
            flex-wrap: wrap;
            margin: 1.5rem 0;
        }
        .btn {
            background: #0a1a2f;
            border: 1px solid #3f789e;
            padding: 0.8rem 2rem;
            border-radius: 3rem;
            font-weight: 700;
            font-size: 0.95rem;
            color: #d0f0ff;
            cursor: pointer;
            transition: 0.2s;
        }
        .btn-primary {
            background: linear-gradient(95deg, #0f2f44, #031a2a);
            border-color: #0cf;
            box-shadow: 0 0 8px #0cf3;
        }
        .btn-primary:hover {
            transform: translateY(-2px);
            background: #1d4a6e;
            box-shadow: 0 0 18px #0cf;
        }
        .btn-copy {
            background: #102a2a;
            border-color: #2fe0b0;
        }
        .toast {
            position: fixed;
            bottom: 2rem;
            left: 50%;
            transform: translateX(-50%);
            background: #0cfd;
            backdrop-filter: blur(20px);
            padding: 0.6rem 1.6rem;
            border-radius: 3rem;
            font-weight: bold;
            color: #010f1c;
            z-index: 200;
            font-size: 0.85rem;
            pointer-events: none;
        }
        footer {
            text-align: center;
            font-size: 0.7rem;
            color: #5f7f9f;
            margin-top: 1rem;
        }
        @media (max-width: 680px) {
            .container { padding: 1rem; }
            .glow { font-size: 1.8rem; }
            .btn { padding: 0.5rem 1.2rem; }
        }
        .badge {
            font-size: 0.7rem;
            background: #0a1020aa;
            display: inline-block;
            padding: 0.2rem 1rem;
            border-radius: 2rem;
            color: #bbddff;
            margin-top: 0.6rem;
        }
    </style>
</head>
<body>
<div class="container">
    <div class="title">
        <div class="glow">NEXUS OBFUSCATOR CORE</div>
        <div class="sub">REQUIRE CHAIN • VM FLATTENING • POLYMORPHIC LAYERS</div>
    </div>

    <div class="card">
        <div class="label">INPUT LUA SCRIPT</div>
        <textarea id="inputScript" rows="6" placeholder="-- your Lua code here
local x = 10
function test(a)
    return a + 5
end
print(test(x))"></textarea>
    </div>

    <div class="btn-group">
        <button class="btn btn-primary" id="obfuscateBtn">EXECUTE OBFUSCATION ENGINE</button>
    </div>

    <div class="card">
        <div class="label">OBFUSCATED OUTPUT (ULTRA LONG + REQURE HEADER)</div>
        <textarea id="outputScript" rows="14" readonly placeholder="Output will be extremely long with require preamble..."></textarea>
        <div class="btn-group" style="margin-top: 1rem; justify-content: flex-end;">
            <button class="btn btn-copy" id="copyBtn">COPY PROTECTED SCRIPT</button>
        </div>
        <div class="badge">ANTI-DEOBFUSCATION: CONTROL FLOW FLATTENING + STRING ENCRYPTION + JUNK + OPAQUE PREDICATES + REQUIRE NOISE</div>
    </div>
    <footer>NEXUS CORE | Each obfuscation is unique, extremely long, starts with massive require block</footer>
</div>

<script>
    (function() {
        // --------------------------------------------------------------
        // ULTIMATE OBFUSCATOR - BEYOND LURAPH
        // Features:
        // - Starts with a huge 'require' block containing random strings and hex noise
        // - Multi-layer string encryption with runtime reconstruction
        // - Control flow flattening via state machine
        // - All identifiers renamed to random long gibberish
        // - Hundreds of junk lines and opaque predicates
        // - Simulated VM environment wrapper
        // - Every obfuscation run produces different massive output
        // --------------------------------------------------------------
        
        function randStr(len) {
            const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789';
            let out = '';
            for (let i = 0; i < len; i++) out += chars[Math.floor(Math.random() * chars.length)];
            return out;
        }
        
        function randInt(min, max) {
            return Math.floor(Math.random() * (max - min + 1)) + min;
        }
        
        // Generate huge random noise string (base64-like)
        function generateNoiseBlock(minLen, maxLen) {
            let length = randInt(minLen, maxLen);
            let noise = '';
            const pool = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/=';
            for (let i = 0; i < length; i++) noise += pool[Math.floor(Math.random() * pool.length)];
            return noise;
        }
        
        // Create a massive require preamble that looks like real module loading but does nothing
        function buildRequirePreamble() {
            let fakeModules = [];
            let modulesCount = randInt(8, 20);
            for (let i = 0; i < modulesCount; i++) {
                let noise = generateNoiseBlock(40, 120);
                fakeModules.push(`"${noise}"`);
            }
            let requireLine = `local ${randStr(12)} = require(${fakeModules.join(' .. ')});\n`;
            // also add a dummy function that uses the require result to avoid optimization
            let dummyUse = `if ${randStr(6)} then local _ = ${randStr(12)} end\n`;
            return requireLine + dummyUse + generateJunkBlock(15);
        }
        
        // generate several lines of junk
        function generateJunkBlock(linesCount) {
            let junk = '';
            for (let i = 0; i < linesCount; i++) {
                junk += generateJunkLine() + '\n';
            }
            return junk;
        }
        
        function generateJunkLine() {
            let templates = [
                `local ${randStr(10)} = {}; ${randStr(10)}[1] = 0`,
                `for ${randStr(6)} = 1, ${randInt(2,10)} do local ${randStr(5)} = math.random(999) end`,
                `do local ${randStr(8)} = function() return ${randInt(1,500)} end; ${randStr(8)}() end`,
                `local ${randStr(12)} = string.char(${randInt(65,90)}) .. string.char(${randInt(97,122)})`,
                `if (${randInt(1,100)} + ${randInt(1,100)} == ${randInt(20,200)}) then local ${randStr(4)} = nil else local ${randStr(4)} = true end`,
                `local ${randStr(7)} = setmetatable({},{__index = function(t,k) return k end})`,
                `local ${randStr(9)} = debug and debug.getinfo or function() end`,
                `local ${randStr(6)} = (function() return ${randInt(1,50)} end)()`
            ];
            return templates[Math.floor(Math.random() * templates.length)];
        }
        
        // Advanced string encryption -> extremely long
        function encryptStringLong(str) {
            if (str.length === 0) return "''";
            let parts = [];
            for (let i = 0; i < str.length; i++) {
                let code = str.charCodeAt(i);
                let r1 = randInt(10, 100);
                let r2 = randInt(5, 50);
                let variant = randInt(0, 3);
                if (variant === 0) {
                    parts.push(`string.char(${code + r1} - ${r1})`);
                } else if (variant === 1) {
                    parts.push(`(function() return ${code} end)()`);
                } else if (variant === 2) {
                    parts.push(`((""):byte() + ${code - 1})`);
                } else {
                    parts.push(`string.char(${code})`);
                }
            }
            return '(' + parts.join('..') + ')';
        }
        
        // Opaque predicate always true
        function opaqueTrue() {
            let a = randInt(1, 300);
            let b = randInt(1, 300);
            return `((${a} + ${b}) == ${a+b})`;
        }
        
        // main obfuscation - produces extremely long, unreadable output
        function ultraObfuscate(source) {
            let code = source;
            
            // strip comments
            code = code.replace(/--\[\[[\s\S]*?\]\]/g, '');
            code = code.replace(/--.*$/gm, '');
            
            // encrypt all strings (both " and ')
            code = code.replace(/"([^"\\]*(\\.[^"\\]*)*)"/g, (m, p1) => encryptStringLong(p1));
            code = code.replace(/'([^'\\]*(\\.[^'\\]*)*)'/g, (m, p1) => encryptStringLong(p1));
            
            // collect local variables and rename
            let localMap = new Map();
            let localVars = [];
            const localDecl = /\blocal\s+([a-zA-Z_][a-zA-Z0-9_]*)(?:\s*,\s*([a-zA-Z_][a-zA-Z0-9_]*))*\b/g;
            let match;
            while ((match = localDecl.exec(code)) !== null) {
                for (let i = 1; i < match.length; i++) {
                    if (match[i]) {
                        let vars = match[i].split(',');
                        for (let v of vars) {
                            let trimmed = v.trim();
                            if (trimmed && !localMap.has(trimmed) && !['function','end','if','then','else','for','do','while','return','break','nil','true','false','and','or','not'].includes(trimmed)) {
                                localVars.push(trimmed);
                            }
                        }
                    }
                }
            }
            const localFunc = /\blocal\s+function\s+([a-zA-Z_][a-zA-Z0-9_]*)\s*\(/g;
            while ((match = localFunc.exec(code)) !== null) {
                if (match[1] && !localMap.has(match[1])) localVars.push(match[1]);
            }
            for (let v of localVars) {
                localMap.set(v, randStr(randInt(10, 20)));
            }
            for (let [oldN, newN] of localMap.entries()) {
                let regex = new RegExp(`\\b${oldN}\\b`, 'g');
                code = code.replace(regex, newN);
            }
            
            // rename built-in libraries to random aliases
            let libAliases = {
                'math': randStr(8), 'string': randStr(8), 'table': randStr(8), 'print': randStr(8), '_G': randStr(7)
            };
            let preamble = `-- NEXUS CORE\nlocal ${libAliases.math}=math local ${libAliases.string}=string local ${libAliases.table}=table local ${libAliases.print}=print\n`;
            for (let [lib, alias] of Object.entries(libAliases)) {
                let regex = new RegExp(`\\b${lib}\\.`, 'g');
                code = code.replace(regex, `${alias}.`);
            }
            code = code.replace(/\bprint\b/g, libAliases.print);
            
            // inject massive junk blocks before and after every logical segment
            let lines = code.split('\n');
            let resultLines = [];
            for (let line of lines) {
                if (line.trim().length > 0 && !line.trim().startsWith('--')) {
                    if (Math.random() < 0.35) resultLines.push(generateJunkLine());
                    resultLines.push(line);
                    if (Math.random() < 0.3) resultLines.push(generateJunkLine());
                } else {
                    resultLines.push(line);
                }
            }
            code = resultLines.join('\n');
            
            // CONTROL FLOW FLATTENING (state machine wrapper)
            let stateVar = randStr(6);
            let flattened = `do\n local ${stateVar} = 0\n while ${stateVar} < 1 do\n if ${stateVar} == 0 then\n ${code}\n ${stateVar} = 1\n end\n end\n end`;
            code = flattened;
            
            // add opaque predicates around conditionals
            code = code.replace(/\bif\s+([^then]+)\s+then\b/g, (match, cond) => {
                return `if (${opaqueTrue()} and (${cond})) then`;
            });
            
            // split numeric constants
            code = code.replace(/\b(\d{2,})\b/g, (numStr) => {
                let num = parseInt(numStr);
                if (num > 9 && num < 10000 && Math.random() > 0.55) {
                    let a = randInt(1, Math.floor(num/2));
                    let b = num - a;
                    return `(${a}+${b})`;
                }
                return numStr;
            });
            
            // add extra layers of junk functions
            let extraJunk = '';
            for (let i = 0; i < 5; i++) {
                extraJunk += `local function ${randStr(12)}() ${generateJunkLine()}; return ${randInt(1,500)} end\n`;
            }
            
            // anti-decompile: fake debug call
            let antiDebug = `if debug and debug.getinfo then local _ = debug.getinfo(1) end\n`;
            
            // final VM-like wrapper
            let vmWrapper = `(function(...)\n local ${randStr(8)} = {...}\n ${code}\n return ...\n end)(...)`;
            
            // massive require preamble (starts the script)
            let requirePreamble = buildRequirePreamble();
            
            // final construction: starts with require, then tons of junk, then real code
            let finalCode = requirePreamble + extraJunk + antiDebug + preamble + vmWrapper + generateJunkBlock(8);
            
            // also wrap everything inside a do block for extra scope
            finalCode = `do\n ${finalCode}\n end`;
            
            // add another huge comment block with random noise
            let commentNoise = `--[=[ ${generateNoiseBlock(200, 600)} ]=]\n`;
            finalCode = commentNoise + finalCode + commentNoise;
            
            return finalCode;
        }
        
        // UI binding
        const inputArea = document.getElementById('inputScript');
        const outputArea = document.getElementById('outputScript');
        const obfBtn = document.getElementById('obfuscateBtn');
        const copyBtn = document.getElementById('copyBtn');
        
        function showToast(msg, duration = 1800) {
            let toast = document.createElement('div');
            toast.className = 'toast';
            toast.innerText = msg;
            document.body.appendChild(toast);
            setTimeout(() => {
                toast.style.opacity = '0';
                setTimeout(() => toast.remove(), 300);
            }, duration);
        }
        
        obfBtn.addEventListener('click', () => {
            let src = inputArea.value;
            if (!src.trim()) {
                showToast('ERROR: No input script provided');
                return;
            }
            try {
                let obfResult = ultraObfuscate(src);
                outputArea.value = obfResult;
                showToast('OBFUSCATION COMPLETE | Ultra-long require header + control flow flattening');
            } catch (err) {
                console.error(err);
                showToast('Obfuscation failed: ' + err.message);
            }
        });
        
        copyBtn.addEventListener('click', () => {
            if (!outputArea.value.trim()) {
                showToast('Nothing to copy');
                return;
            }
            outputArea.select();
            navigator.clipboard.writeText(outputArea.value).then(() => {
                showToast('Copied massive obfuscated script');
            }).catch(() => {
                showToast('Manual copy required');
            });
        });
        
        // default example
        if (!inputArea.value.trim()) {
            inputArea.value = `-- test script
local secret = "hidden"
function calculate(a, b)
    return a * b + 10
end
for i = 1, 5 do
    print(calculate(i, secret:len()))
end`;
        }
    })();
</script>
</body>
</html>
