# ARUM
Goold
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>THE AURA | GLOBAL HUB</title>
    <style>
        body { background-color: #000; color: #00d4ff; font-family: 'Orbitron', sans-serif; text-align: center; padding: 50px; }
        .hub-title { font-size: 3em; letter-spacing: 10px; border-bottom: 2px solid #00d4ff; display: inline-block; padding-bottom: 10px; }
        .grid-access { display: flex; justify-content: center; gap: 40px; margin-top: 100px; flex-wrap: wrap; }
        .node { 
            width: 200px; padding: 30px; border: 1px solid #00d4ff; 
            cursor: pointer; transition: 0.3s; background: rgba(0, 212, 255, 0.05); 
        }
        .node:hover { background: #00d4ff; color: #000; box-shadow: 0 0 50px #00d4ff; }
        .footer-info { margin-top: 150px; font-size: 0.7em; opacity: 0.6; }
    </style>
</head>
<body>

    <div class="hub-title">THE AURA HUB</div>
    <p>INITIATED BY: ANAS GHABASH | PROJECT STATUS: BETA</p>

    <div class="grid-access">
        <div class="node" onclick="location.href='vault.html'">
            <h3>THE VAULT</h3>
            <p>Visual Records & History</p>
        </div>
        <div class="node" onclick="location.href='chat.html'">
            <h3>SECURE CHAT</h3>
            <p>Encrypted Channels</p>
        </div>
        <div class="node" onclick="location.href='protocol.html'">
            <h3>OMEGA PROTOCOL</h3>
            <p>System Details</p>
        </div>
    </div>

    <div class="footer-info">
        CLASSIFICATION: OMEGA-PROTOCOL - EYES ONLY<br>
        DARAYYA - SYRIA | 2026
    </div>

</body>
</html>
