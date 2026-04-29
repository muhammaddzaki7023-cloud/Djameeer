# Djameeer
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>AI Chatbot Sederhana</title>
    <style>
        body { font-family: Arial; margin: 0px; }
        #chatbox { width: 100%; height: 250px; border: 1px solid #ccc; padding: 0px; overflow-y: scroll; }
        #userInput { width: 80%; padding: 10px; }
        button { padding: 10px 10px; }
    </style>
</head>
<body>

<h2>Ai Biasa</h2>

<div id="chatbox"></div><br>

<input type="text" id="userInput" placeholder="Tulis pesan..." onkeydown="if(event.key==='Enter') sendMessage()">
<button onclick="sendMessage()">Kirim</button>

<script>
    function replyAI(message) {
    message = message.toLowerCase();

    if (message.includes("halo") || message.includes("hai")) {
        return "Halo! Ada yang bisa saya bantu?";
    }
    
    if (message.includes("nama kamu siapa?")) {
    	return "maaf saya hanya ai, dan tidak memiliki nama tetap.";
    }

    if (message.includes("siapa kamu")) {
        return "Saya adalah AI sederhana buatan JavaScript.";
    }

    if (message.includes("jam brp skrg?")) {
        return "Sekarang jam: " + new Date().toLocaleTimeString();
    }

    if (message.includes("tnggl brp skrg")) {
        return "Hari ini: " + new Date().toLocaleDateString();
    }
    
     if (message.includes("tanggal brp skrg")) {
        return "Hari ini: " + new Date().toLocaleDateString();
    }
    
    if (message.includes("siapa yg buat kamu")) {
    return "adalah pokonya, dia masih smp.";
	}
    
    if (message.includes("siapa itu alfath")) {
    return "org kocak dia mah, udh sok ganteng kocak lagi, tapi dia baik brayyy.";
	}
    
    
    if (message.includes("tau alfath gk?")) {
    return "tau lah, org kocak dia mah, udh sok ganteng kocak lagi, tapi dia baik brayyy.";
	}


	if (message.includes("siapa yg ciptain kamu")) {
    return "adalah pokonya, dia masih smp.";
    }
    
    if (message.includes("siapa yg ciptaim kamu")) {
    return "adalah pokonya, dia masih smp.";
    }
    

    return "Maaf, saya belum mengerti. Coba pertanyaan lain!";
}

function sendMessage() {
    const input = document.getElementById("userInput");
    const chatbox = document.getElementById("chatbox");

    const userText = input.value.trim();
    if (userText === "") return;

    chatbox.innerHTML += "<b>Anda:</b> " + userText + "<br>";

    const response = replyAI(userText);
    chatbox.innerHTML += "<b>AI:</b> " + response + "<br><br>";

    input.value = "";
    chatbox.scrollTop = chatbox.scrollHeight;
}
</script>

</body>
</html>
