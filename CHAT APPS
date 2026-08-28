* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  touch-action: manipulation;
}

.chat-app {
  height: 100vh;
  display: flex;
  flex-direction: column;
  background: white;
  color: #333;
  max-width: 500px;
  margin: 0 auto;
  transition: background 0.3s;
  -webkit-user-select: none;
  user-select: none;
}

.chat-app.dark-mode {
  background: #1e1e1e;
  color: #f0f0f0;
}

.chat-app.dark-mode .header {
  background: #2a2a2a;
}

.chat-app.dark-mode .search-input {
  background: #333;
  color: #f0f0f0;
  border-color: #444;
}

.chat-app.dark-mode .message.received .message-content {
  background: #333;
  color: #f0f0f0;
}

.chat-app.dark-mode .input-area {
  background: #2a2a2a;
  border-top-color: #444;
}

.chat-app.dark-mode .message-input {
  background: #333;
  color: #f0f0f0;
  border-color: #444;
}

.header {
  padding: 1rem;
  background: #007BFF;
  color: white;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
}

.header-left {
  display: flex;
  align-items: center;
  gap: 12px;
}

.avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
}

.header h2 {
  margin: 0;
  font-size: 18px;
}

.header p {
  margin: 0;
  font-size: 12px;
  opacity: 0.9;
}

.status {
  margin-top: 4px !important;
}

.status.online {
  color: #90EE90;
}

.status.offline {
  color: #ccc;
}

.dark-mode-toggle {
  background: rgba(255, 255, 255, 0.2);
  border: none;
  color: white;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  cursor: pointer;
  font-size: 18px;
  transition: background 0.3s;
}

.dark-mode-toggle:hover {
  background: rgba(255, 255, 255, 0.3);
}

.search-container {
  padding: 8px 1rem;
  border-bottom: 1px solid #ddd;
}

.search-input {
  width: 100%;
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 20px;
  font-size: 14px;
  outline: none;
}

.search-input:focus {
  border-color: #007BFF;
}

.messages {
  flex: 1;
  overflow-y: auto;
  padding: 1rem;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.message {
  display: flex;
  align-items: flex-end;
  gap: 8px;
  max-width: 85%;
  position: relative;
  touch-action: none;
}

.message.sent {
  align-self: flex-end;
  flex-direction: row-reverse;
}

.message.received {
  align-self: flex-start;
}

.message-content {
  display: flex;
  flex-direction: column;
  padding: 10px 14px;
  border-radius: 12px;
  word-wrap: break-word;
}

.message.sent .message-content {
  background: #007BFF;
  color: white;
}

.message.received .message-content {
  background: #f0f0f0;
  color: black;
}

.reply-preview {
  border-left: 3px solid;
  padding: 8px 10px;
  margin-bottom: 8px;
  border-radius: 4px;
  background: rgba(0, 0, 0, 0.1);
}

.message.sent .reply-preview {
  border-left-color: white;
}

.message.received .reply-preview {
  border-left-color: #007BFF;
}

.reply-user {
  margin: 0;
  font-size: 12px;
  font-weight: bold;
  opacity: 0.8;
}

.reply-text {
  margin: 4px 0 0 0;
  font-size: 12px;
  opacity: 0.9;
}

.message .text {
  margin: 0;
  font-size: 14px;
}

.message .text.unsent {
  font-style: italic;
  opacity: 0.6;
}

.message-footer {
  display: flex;
  align-items: center;
  gap: 6px;
  margin-top: 4px;
}

.message .time {
  font-size: 11px;
  opacity: 0.6;
}

.read-receipt {
  font-size: 11px;
  opacity: 0.8;
  color: #87CEEB;
}

.reactions-container {
  margin-top: 6px;
}

.reactions {
  display: flex;
  gap: 4px;
  flex-wrap: wrap;
}

.reaction {
  background: rgba(0, 0, 0, 0.1);
  padding: 4px 8px;
  border-radius: 12px;
  font-size: 12px;
  cursor: pointer;
  transition: background 0.2s;
}

.reaction:hover {
  background: rgba(0, 0, 0, 0.2);
}

/* Long Press Emoji Picker */
.long-press-picker {
  position: absolute;
  bottom: 100%;
  left: 50%;
  transform: translateX(-50%);
  background: white;
  border-radius: 12px;
  padding: 10px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
  margin-bottom: 10px;
  z-index: 1000;
  animation: popIn 0.3s ease;
}

.chat-app.dark-mode .long-press-picker {
  background: #333;
}

@keyframes popIn {
  0% {
    transform: translateX(-50%) scale(0.8);
    opacity: 0;
  }
  100% {
    transform: translateX(-50%) scale(1);
    opacity: 1;
  }
}

.emoji-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 8px;
}

.long-press-emoji {
  width: 40px;
  height: 40px;
  border: none;
  background: #f0f0f0;
  border-radius: 8px;
  font-size: 24px;
  cursor: pointer;
  transition: all 0.2s;
  display: flex;
  align-items: center;
  justify-content: center;
}

.chat-app.dark-mode .long-press-emoji {
  background: #444;
}

.long-press-emoji:active {
  transform: scale(0.9);
}

.message-actions {
  display: flex;
  align-items: center;
  gap: 4px;
  opacity: 0;
  transition: opacity 0.3s;
}

.message:hover .message-actions {
  opacity: 1;
}

.emoji-picker {
  display: flex;
  gap: 2px;
  background: white;
  padding: 4px 8px;
  border-radius: 8px;
  border: 1px solid #ddd;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.chat-app.dark-mode .emoji-picker {
  background: #333;
  border-color: #444;
}

.emoji-btn {
  background: none;
  border: none;
  cursor: pointer;
  font-size: 16px;
  padding: 4px;
  transition: transform 0.2s;
}

.emoji-btn:hover {
  transform: scale(1.2);
}

.action-btn {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  border: 1px solid #ddd;
  background: white;
  color: #333;
  cursor: pointer;
  font-size: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
}

.chat-app.dark-mode .action-btn {
  background: #444;
  border-color: #555;
  color: #f0f0f0;
}

.action-btn:hover {
  transform: scale(1.1);
}

.reply-btn:hover {
  background: #4CAF50;
  color: white;
  border-color: #4CAF50;
}

.forward-btn:hover {
  background: #2196F3;
  color: white;
  border-color: #2196F3;
}

.unsend-btn:hover {
  background: #FF9800;
  color: white;
  border-color: #FF9800;
}

.delete-btn:hover {
  background: #f44336;
  color: white;
  border-color: #f44336;
}

.swipe-hint {
  position: absolute;
  left: -50px;
  top: 50%;
  transform: translateY(-50%);
  font-size: 12px;
  color: #999;
  opacity: 0;
  transition: opacity 0.3s;
  white-space: nowrap;
}

.message.received:hover .swipe-hint {
  opacity: 0.7;
}

.typing-indicator {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 14px;
  background: #f0f0f0;
  border-radius: 12px;
  width: fit-content;
  margin-bottom: 12px;
}

.chat-app.dark-mode .typing-indicator {
  background: #333;
}

.typing-indicator p {
  font-size: 14px;
  color: #666;
  margin: 0;
}

.chat-app.dark-mode .typing-indicator p {
  color: #aaa;
}

.typing-dots {
  display: flex;
  gap: 4px;
  align-items: center;
}

.typing-dots span {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #999;
  animation: typing 1.4s infinite;
}

.typing-dots span:nth-child(2) {
  animation-delay: 0.2s;
}

.typing-dots span:nth-child(3) {
  animation-delay: 0.4s;
}

@keyframes typing {
  0%, 60%, 100% {
    opacity: 0.3;
  }
  30% {
    opacity: 1;
  }
}

.reply-container {
  padding: 10px 1rem;
  background: #f5f5f5;
  border-top: 1px solid #ddd;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
}

.chat-app.dark-mode .reply-container {
  background: #333;
  border-top-color: #444;
}

.replying-to {
  flex: 1;
}

.replying-to p {
  margin: 0;
  font-size: 12px;
  color: #666;
}

.chat-app.dark-mode .replying-to p {
  color: #aaa;
}

.reply-quote {
  margin-top: 4px !important;
  font-weight: 500;
  color: #333;
}

.chat-app.dark-mode .reply-quote {
  color: #f0f0f0;
}

.cancel-reply {
  width: 24px;
  height: 24px;
  border-radius: 50%;
  border: none;
  background: #ff4444;
  color: white;
  cursor: pointer;
  font-size: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.cancel-reply:hover {
  background: #cc0000;
}

.input-area {
  padding: 1rem;
  background: white;
  border-top: 1px solid #ddd;
  display: flex;
  gap: 8px;
}

.message-input {
  flex: 1;
  padding: 10px 12px;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-size: 14px;
}

.message-input:focus {
  outline: none;
  border-color: #007BFF;
}

.send-btn {
  padding: 10px 20px;
  background: #007BFF;
  color: white;
  border: none;
  border-radius: 8px;
  font-weight: bold;
  cursor: pointer;
}

.send-btn:hover {
  background: #0056b3;
}

::-webkit-scrollbar {
  width: 8px;
}

::-webkit-scrollbar-track {
  background: transparent;
}

::-webkit-scrollbar-thumb {
  background: #ccc;
  border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
  background: #999;
}
