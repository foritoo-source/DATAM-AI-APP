<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>DATAM AI beta</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@300;400;500;600;700&family=Orbitron:wght@400;700;900&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --bg-primary: #080808;
    --bg-secondary: #0f0f0f;
    --bg-card: rgba(255,255,255,0.04);
    --bg-input: rgba(255,255,255,0.06);
    --bg-sidebar: #0a0a0a;
    --border: rgba(255,255,255,0.08);
    --border-focus: rgba(255,255,255,0.25);
    --text-primary: #f0f0f0;
    --text-secondary: #888;
    --text-muted: #555;
    --accent: #ffffff;
    --accent-red: #ff3b3b;
    --accent-glow: rgba(255,255,255,0.08);
    --msg-user-bg: rgba(255,255,255,0.1);
    --msg-bot-bg: rgba(255,255,255,0.04);
    --modal-bg: rgba(10,10,10,0.97);
    --shadow-glow: 0 0 40px rgba(255,255,255,0.03);
    --radius-sm: 10px;
    --radius-md: 16px;
    --radius-lg: 22px;
    --radius-xl: 30px;
    --font-fa: 'Vazirmatn', sans-serif;
    --font-en: 'Orbitron', monospace;
    --font-ui: 'Inter', sans-serif;
    --transition: all 0.35s cubic-bezier(0.4,0,0.2,1);
    --transition-fast: all 0.18s cubic-bezier(0.4,0,0.2,1);
    --transition-bounce: all 0.45s cubic-bezier(0.34,1.56,0.64,1);
  }
  .light-mode {
    --bg-primary: #f2f2f7;
    --bg-secondary: #ffffff;
    --bg-card: rgba(0,0,0,0.04);
    --bg-input: rgba(0,0,0,0.05);
    --bg-sidebar: #f8f8fa;
    --border: rgba(0,0,0,0.08);
    --border-focus: rgba(0,0,0,0.3);
    --text-primary: #1a1a1a;
    --text-secondary: #555;
    --text-muted: #aaa;
    --accent-glow: rgba(0,0,0,0.05);
    --msg-user-bg: rgba(0,0,0,0.08);
    --msg-bot-bg: rgba(0,0,0,0.03);
    --modal-bg: rgba(242,242,247,0.97);
    --shadow-glow: 0 0 40px rgba(0,0,0,0.06);
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }

  html, body {
    height: 100%; width: 100%;
    overflow: hidden;
    background: var(--bg-primary);
    color: var(--text-primary);
    font-family: var(--font-fa);
    transition: background 0.4s, color 0.4s;
  }

  /* ======= SCROLLBAR ======= */
  ::-webkit-scrollbar { width: 4px; }
  ::-webkit-scrollbar-track { background: transparent; }
  ::-webkit-scrollbar-thumb { background: rgba(255,255,255,0.1); border-radius: 2px; }
  .light-mode ::-webkit-scrollbar-thumb { background: rgba(0,0,0,0.12); }

  /* ======= NOISE TEXTURE OVERLAY ======= */
  body::before {
    content: '';
    position: fixed; inset: 0; z-index: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
    pointer-events: none; opacity: 0.4;
  }

  /* ======= SCREENS ======= */
  .screen {
    position: fixed; inset: 0; z-index: 10;
    display: flex; flex-direction: column;
    background: var(--bg-primary);
    transition: var(--transition);
  }
  .screen.hidden { opacity: 0; pointer-events: none; transform: scale(0.96); }

  /* ======= LOGIN SCREEN ======= */
  #loginScreen {
    align-items: center;
    justify-content: center;
    padding: 24px;
    background: radial-gradient(ellipse at 50% 0%, rgba(255,255,255,0.04) 0%, transparent 70%), var(--bg-primary);
  }
  .login-glow {
    position: absolute; top: -100px; left: 50%; transform: translateX(-50%);
    width: 500px; height: 500px;
    background: radial-gradient(circle, rgba(255,255,255,0.04) 0%, transparent 70%);
    pointer-events: none;
  }
  .login-header {
    text-align: center; margin-bottom: 40px;
    animation: fadeInDown 0.7s ease both;
  }
  .login-header .brand {
    font-family: var(--font-en);
    font-size: 22px; font-weight: 700;
    letter-spacing: 3px;
    color: var(--text-primary);
  }
  .login-header .brand span {
    color: var(--accent-red);
    font-size: 11px; font-weight: 400;
    letter-spacing: 2px;
    vertical-align: super; margin-right: 6px;
    font-family: var(--font-ui);
  }
  .login-header p {
    margin-top: 8px;
    color: var(--text-muted);
    font-size: 13px; font-weight: 300;
  }

  .login-card {
    width: 100%; max-width: 400px;
    background: var(--bg-card);
    border: 1px solid var(--border);
    border-radius: var(--radius-xl);
    padding: 32px 28px;
    backdrop-filter: blur(20px);
    box-shadow: 0 24px 80px rgba(0,0,0,0.5), inset 0 1px 0 rgba(255,255,255,0.06);
    animation: fadeInUp 0.8s 0.1s ease both;
  }

  .field-group {
    position: relative; margin-bottom: 20px;
  }
  .field-group label {
    position: absolute; top: 50%; right: 16px;
    transform: translateY(-50%);
    font-size: 14px; color: var(--text-muted);
    pointer-events: none;
    transition: var(--transition);
    font-family: var(--font-fa);
  }
  .field-group input:focus ~ label,
  .field-group input:not(:placeholder-shown) ~ label {
    top: 10px; font-size: 11px;
    color: var(--text-secondary);
    transform: none;
  }
  .field-group input {
    width: 100%; padding: 20px 16px 8px;
    background: var(--bg-input);
    border: 1px solid var(--border);
    border-radius: var(--radius-md);
    color: var(--text-primary);
    font-size: 15px;
    font-family: var(--font-fa);
    outline: none;
    transition: var(--transition);
    caret-color: var(--text-primary);
  }
  .field-group input::placeholder { color: transparent; }
  .field-group input:focus {
    border-color: var(--border-focus);
    background: rgba(255,255,255,0.08);
    box-shadow: 0 0 0 3px rgba(255,255,255,0.04);
  }
  .light-mode .field-group input:focus {
    box-shadow: 0 0 0 3px rgba(0,0,0,0.06);
  }

  .optional-badge {
    position: absolute; left: 16px; top: 50%;
    transform: translateY(-50%);
    font-size: 10px; color: var(--text-muted);
    background: rgba(255,255,255,0.06);
    padding: 2px 7px; border-radius: 20px;
    pointer-events: none;
  }
  .field-group input:focus ~ .optional-badge,
  .field-group input:not(:placeholder-shown) ~ .optional-badge { opacity: 0; }

  .confirm-btn {
    width: 100%; padding: 16px;
    margin-top: 8px;
    background: var(--text-primary);
    color: var(--bg-primary);
    border: none; border-radius: var(--radius-md);
    font-size: 17px; font-family: var(--font-fa); font-weight: 600;
    cursor: pointer;
    transition: var(--transition-bounce);
    position: relative; overflow: hidden;
    letter-spacing: 1px;
  }
  .confirm-btn:disabled {
    opacity: 0.25; cursor: not-allowed;
    transform: none !important;
  }
  .confirm-btn:not(:disabled):hover { transform: translateY(-2px); box-shadow: 0 12px 40px rgba(255,255,255,0.15); }
  .confirm-btn:not(:disabled):active { transform: scale(0.97); }
  .confirm-btn::after {
    content: '';
    position: absolute; inset: 0;
    background: linear-gradient(135deg, rgba(255,255,255,0.1), transparent);
    opacity: 0; transition: opacity 0.3s;
  }
  .confirm-btn:hover::after { opacity: 1; }

  /* ======= CHAT SCREEN ======= */
  #chatScreen {
    flex-direction: column;
    background: var(--bg-primary);
  }

  /* ENTRANCE ANIMATION */
  .entrance-overlay {
    position: fixed; inset: 0; z-index: 999;
    background: var(--bg-primary);
    display: flex; align-items: center; justify-content: center;
    flex-direction: column; gap: 16px;
    animation: entranceOut 0.6s 1.8s ease forwards;
    pointer-events: none;
  }
  .entrance-brand {
    font-family: var(--font-en);
    font-size: 28px; font-weight: 900;
    letter-spacing: 5px;
    color: var(--text-primary);
    animation: entranceBrand 1.6s ease both;
  }
  .entrance-brand span { color: var(--accent-red); }
  .entrance-line {
    width: 60px; height: 1px;
    background: linear-gradient(90deg, transparent, var(--text-primary), transparent);
    animation: entranceLine 1.2s 0.3s ease both;
  }
  @keyframes entranceBrand {
    0% { opacity: 0; transform: translateY(20px) scale(0.9); filter: blur(10px); }
    60% { opacity: 1; transform: translateY(0) scale(1); filter: blur(0); }
    100% { opacity: 1; }
  }
  @keyframes entranceLine {
    0% { width: 0; opacity: 0; }
    100% { width: 60px; opacity: 1; }
  }
  @keyframes entranceOut {
    0% { opacity: 1; transform: scale(1); }
    100% { opacity: 0; transform: scale(1.08); pointer-events: none; }
  }

  /* TOP HEADER */
  .chat-header {
    display: flex; align-items: center;
    padding: 14px 18px 12px;
    background: rgba(8,8,8,0.9);
    backdrop-filter: blur(20px);
    border-bottom: 1px solid var(--border);
    position: relative; z-index: 50;
    flex-shrink: 0;
    transition: background 0.4s;
  }
  .light-mode .chat-header { background: rgba(242,242,247,0.9); }

  .header-hamburger {
    width: 38px; height: 38px;
    display: flex; align-items: center; justify-content: center;
    border-radius: 50%;
    background: var(--bg-card);
    border: 1px solid var(--border);
    cursor: pointer;
    transition: var(--transition-bounce);
    flex-shrink: 0;
  }
  .header-hamburger:hover { background: var(--bg-input); transform: scale(1.08); }
  .header-hamburger:active { transform: scale(0.92); }
  .hamburger-icon { display: flex; flex-direction: column; gap: 4px; }
  .hamburger-icon span {
    display: block; width: 16px; height: 1.5px;
    background: var(--text-primary);
    border-radius: 2px;
    transition: var(--transition);
  }

  .header-brand {
    flex: 1; text-align: center;
    font-family: var(--font-en);
    font-size: 15px; font-weight: 700;
    letter-spacing: 2.5px;
    color: var(--text-primary);
    display: flex; align-items: center; justify-content: center; gap: 8px;
  }
  .header-brand .beta-tag {
    font-size: 9px; font-weight: 600;
    letter-spacing: 1.5px;
    color: var(--accent-red);
    background: rgba(255,59,59,0.12);
    padding: 2px 7px; border-radius: 20px;
    border: 1px solid rgba(255,59,59,0.2);
    font-family: var(--font-ui);
    animation: betaPulse 3s ease infinite;
  }
  @keyframes betaPulse {
    0%,100% { box-shadow: 0 0 0 0 rgba(255,59,59,0); }
    50% { box-shadow: 0 0 8px 2px rgba(255,59,59,0.15); }
  }

  .header-profile {
    width: 38px; height: 38px;
    border-radius: 50%;
    background: var(--bg-input);
    border: 1px solid var(--border);
    cursor: pointer;
    overflow: hidden;
    display: flex; align-items: center; justify-content: center;
    transition: var(--transition-bounce);
    flex-shrink: 0;
  }
  .header-profile:hover { transform: scale(1.08); border-color: var(--border-focus); }
  .header-profile:active { transform: scale(0.92); }
  .header-profile img { width: 100%; height: 100%; object-fit: cover; display: none; }
  .profile-placeholder svg { width: 20px; height: 20px; fill: var(--text-muted); }

  /* SIDEBAR */
  .sidebar-overlay {
    position: fixed; inset: 0; z-index: 200;
    background: rgba(0,0,0,0.6);
    opacity: 0; pointer-events: none;
    transition: opacity 0.35s ease;
    backdrop-filter: blur(4px);
  }
  .sidebar-overlay.open { opacity: 1; pointer-events: all; }

  .sidebar {
    position: fixed; top: 0; right: -320px; height: 100%;
    width: 300px; z-index: 201;
    background: var(--bg-sidebar);
    border-left: 1px solid var(--border);
    display: flex; flex-direction: column;
    transition: right 0.4s cubic-bezier(0.4,0,0.2,1);
    box-shadow: -20px 0 60px rgba(0,0,0,0.5);
  }
  .sidebar.open { right: 0; }

  .sidebar-header {
    display: flex; align-items: center; justify-content: space-between;
    padding: 20px 18px 16px;
    border-bottom: 1px solid var(--border);
    flex-shrink: 0;
  }
  .sidebar-title {
    font-size: 16px; font-weight: 600;
    color: var(--text-primary);
    letter-spacing: 0.5px;
  }
  .sidebar-close {
    width: 32px; height: 32px;
    border-radius: 50%;
    background: var(--bg-card);
    border: 1px solid var(--border);
    cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    font-size: 18px; color: var(--text-secondary);
    transition: var(--transition-bounce);
  }
  .sidebar-close:hover { background: rgba(255,59,59,0.1); color: var(--accent-red); border-color: rgba(255,59,59,0.2); transform: rotate(90deg); }

  .new-chat-btn {
    margin: 14px 16px;
    padding: 13px 16px;
    background: var(--bg-card);
    border: 1px dashed var(--border);
    border-radius: var(--radius-md);
    color: var(--text-primary);
    font-size: 14px; font-family: var(--font-fa);
    cursor: pointer;
    display: flex; align-items: center; justify-content: center; gap: 8px;
    transition: var(--transition-bounce);
    flex-shrink: 0;
  }
  .new-chat-btn:hover { background: var(--bg-input); border-color: var(--border-focus); transform: translateY(-1px); }
  .new-chat-btn:active { transform: scale(0.97); }
  .new-chat-btn .plus { font-size: 18px; opacity: 0.7; }

  .history-list {
    flex: 1; overflow-y: auto; padding: 8px 12px;
  }
  .history-item {
    padding: 12px 14px;
    border-radius: var(--radius-sm);
    cursor: pointer;
    margin-bottom: 4px;
    transition: var(--transition-fast);
    position: relative;
    user-select: none;
  }
  .history-item:hover { background: var(--bg-card); }
  .history-item.active { background: var(--bg-input); }
  .history-item-title {
    font-size: 13px; color: var(--text-primary);
    white-space: nowrap; overflow: hidden; text-overflow: ellipsis;
    font-weight: 400;
  }
  .history-item-time {
    font-size: 11px; color: var(--text-muted);
    margin-top: 3px;
  }
  .history-empty {
    text-align: center; padding: 40px 20px;
    color: var(--text-muted); font-size: 13px; line-height: 1.8;
  }

  /* MAIN CHAT AREA */
  .chat-body {
    flex: 1; overflow-y: auto;
    padding: 20px 16px;
    display: flex; flex-direction: column;
    position: relative;
  }

  .welcome-center {
    position: absolute; inset: 0;
    display: flex; align-items: center; justify-content: center; flex-direction: column; gap: 12px;
    pointer-events: none;
    transition: opacity 0.5s ease, transform 0.5s ease;
  }
  .welcome-center.hidden { opacity: 0; transform: translateY(-20px); }
  .welcome-icon {
    width: 56px; height: 56px;
    border-radius: 50%;
    background: var(--bg-card);
    border: 1px solid var(--border);
    display: flex; align-items: center; justify-content: center;
    animation: welcomePulse 3s ease infinite;
  }
  @keyframes welcomePulse {
    0%,100% { box-shadow: 0 0 0 0 rgba(255,255,255,0.04); }
    50% { box-shadow: 0 0 0 12px rgba(255,255,255,0); }
  }
  .welcome-icon svg { width: 26px; height: 26px; opacity: 0.5; }
  .welcome-text {
    font-size: 20px; font-weight: 500;
    color: var(--text-primary); opacity: 0.6;
    text-align: center; line-height: 1.6;
  }
  .welcome-sub {
    font-size: 13px; color: var(--text-muted);
  }

  /* MESSAGES */
  .messages-container {
    display: flex; flex-direction: column; gap: 14px;
    min-height: 0;
  }
  .message {
    display: flex; gap: 10px;
    animation: msgIn 0.4s cubic-bezier(0.34,1.56,0.64,1) both;
    max-width: 85%;
  }
  @keyframes msgIn {
    0% { opacity: 0; transform: translateY(16px) scale(0.95); }
    100% { opacity: 1; transform: translateY(0) scale(1); }
  }
  .message.user { flex-direction: row-reverse; align-self: flex-end; }
  .message.bot { align-self: flex-start; }
  .msg-avatar {
    width: 30px; height: 30px; border-radius: 50%;
    background: var(--bg-card); border: 1px solid var(--border);
    display: flex; align-items: center; justify-content: center;
    flex-shrink: 0; overflow: hidden;
    font-size: 12px;
  }
  .msg-avatar.bot-avatar { background: rgba(255,255,255,0.05); }
  .msg-bubble {
    padding: 11px 15px;
    border-radius: var(--radius-md);
    font-size: 14px; line-height: 1.65;
    word-break: break-word;
  }
  .message.user .msg-bubble {
    background: var(--msg-user-bg);
    border: 1px solid rgba(255,255,255,0.1);
    border-radius: var(--radius-md) var(--radius-md) 4px var(--radius-md);
    color: var(--text-primary);
  }
  .message.bot .msg-bubble {
    background: var(--msg-bot-bg);
    border: 1px solid var(--border);
    border-radius: var(--radius-md) var(--radius-md) var(--radius-md) 4px;
    color: var(--text-primary);
  }
  .msg-time {
    font-size: 10px; color: var(--text-muted);
    margin-top: 4px;
    text-align: right;
  }
  .message.bot .msg-time { text-align: left; }

  /* TYPING INDICATOR */
  .typing-indicator {
    display: flex; gap: 10px; align-items: flex-end;
    animation: msgIn 0.3s ease both;
    align-self: flex-start;
  }
  .typing-bubble {
    padding: 12px 16px;
    background: var(--msg-bot-bg);
    border: 1px solid var(--border);
    border-radius: var(--radius-md) var(--radius-md) var(--radius-md) 4px;
    display: flex; gap: 5px; align-items: center;
  }
  .typing-dot {
    width: 6px; height: 6px; border-radius: 50%;
    background: var(--text-muted);
    animation: typingBounce 1.4s ease infinite;
  }
  .typing-dot:nth-child(2) { animation-delay: 0.2s; }
  .typing-dot:nth-child(3) { animation-delay: 0.4s; }
  @keyframes typingBounce {
    0%,60%,100% { transform: translateY(0); opacity: 0.4; }
    30% { transform: translateY(-6px); opacity: 1; }
  }

  /* IMAGE PREVIEW IN MSG */
  .msg-image {
    max-width: 200px; border-radius: var(--radius-sm);
    display: block; margin-bottom: 6px;
  }

  /* CHAT INPUT */
  .chat-input-area {
    padding: 12px 16px 20px;
    background: rgba(8,8,8,0.95);
    border-top: 1px solid var(--border);
    backdrop-filter: blur(20px);
    flex-shrink: 0;
    transition: background 0.4s;
  }
  .light-mode .chat-input-area { background: rgba(242,242,247,0.95); }

  .input-toolbar {
    display: flex; align-items: center; gap: 10px;
  }
  .toolbar-btn {
    width: 38px; height: 38px;
    border-radius: 50%;
    background: var(--bg-card);
    border: 1px solid var(--border);
    cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    transition: var(--transition-bounce);
    flex-shrink: 0;
    color: var(--text-muted);
  }
  .toolbar-btn:hover { background: var(--bg-input); border-color: var(--border-focus); transform: scale(1.1); color: var(--text-primary); }
  .toolbar-btn:active { transform: scale(0.9); }

  .input-wrapper {
    flex: 1;
    display: flex; align-items: center;
    background: var(--bg-input);
    border: 1px solid var(--border);
    border-radius: var(--radius-xl);
    padding: 0 8px 0 14px;
    transition: var(--transition);
    gap: 6px;
  }
  .input-wrapper:focus-within { border-color: var(--border-focus); background: rgba(255,255,255,0.08); box-shadow: 0 0 0 3px rgba(255,255,255,0.03); }
  .light-mode .input-wrapper:focus-within { box-shadow: 0 0 0 3px rgba(0,0,0,0.04); }

  #messageInput {
    flex: 1; background: none; border: none; outline: none;
    color: var(--text-primary); font-size: 14px; font-family: var(--font-fa);
    padding: 11px 0; resize: none; max-height: 120px;
    line-height: 1.5; caret-color: var(--text-primary);
  }
  #messageInput::placeholder { color: var(--text-muted); }

  .send-btn {
    width: 34px; height: 34px; border-radius: 50%;
    background: var(--text-primary);
    border: none; cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    transition: var(--transition-bounce);
    flex-shrink: 0;
  }
  .send-btn:disabled { opacity: 0.3; cursor: not-allowed; transform: none !important; }
  .send-btn:not(:disabled):hover { transform: scale(1.12) rotate(-5deg); box-shadow: 0 4px 16px rgba(255,255,255,0.2); }
  .send-btn:not(:disabled):active { transform: scale(0.9); }
  .send-btn svg { width: 16px; height: 16px; fill: var(--bg-primary); transition: var(--transition); }

  /* THEME TOGGLE */
  .theme-toggle {
    width: 38px; height: 38px;
    border-radius: 50%;
    background: var(--bg-card);
    border: 1px solid var(--border);
    cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    transition: var(--transition-bounce);
    flex-shrink: 0;
    overflow: hidden; position: relative;
  }
  .theme-toggle:hover { transform: scale(1.1) rotate(20deg); border-color: var(--border-focus); }
  .theme-toggle:active { transform: scale(0.9); }
  .theme-icon { position: absolute; transition: all 0.4s cubic-bezier(0.34,1.56,0.64,1); }
  .theme-icon.moon { opacity: 1; transform: rotate(0deg) scale(1); }
  .theme-icon.sun { opacity: 0; transform: rotate(180deg) scale(0.5); }
  .light-mode .theme-icon.moon { opacity: 0; transform: rotate(-180deg) scale(0.5); }
  .light-mode .theme-icon.sun { opacity: 1; transform: rotate(0deg) scale(1); }

  /* ATTACH PREVIEW */
  .attach-preview {
    margin: 0 16px 8px;
    display: none; align-items: center; gap: 10px;
    background: var(--bg-card);
    border: 1px solid var(--border);
    border-radius: var(--radius-md);
    padding: 10px 12px;
    animation: fadeInUp 0.3s ease;
  }
  .attach-preview.show { display: flex; }
  .attach-preview-img {
    width: 44px; height: 44px; border-radius: 8px;
    object-fit: cover;
  }
  .attach-preview-name {
    flex: 1; font-size: 12px; color: var(--text-secondary);
    white-space: nowrap; overflow: hidden; text-overflow: ellipsis;
  }
  .attach-remove {
    width: 24px; height: 24px; border-radius: 50%;
    background: rgba(255,59,59,0.15); border: 1px solid rgba(255,59,59,0.2);
    display: flex; align-items: center; justify-content: center;
    cursor: pointer; font-size: 13px; color: var(--accent-red);
    transition: var(--transition-fast);
  }
  .attach-remove:hover { background: rgba(255,59,59,0.3); }

  /* PROFILE PANEL */
  .panel-overlay {
    position: fixed; inset: 0; z-index: 300;
    background: rgba(0,0,0,0.6);
    opacity: 0; pointer-events: none;
    transition: opacity 0.3s ease;
    backdrop-filter: blur(6px);
  }
  .panel-overlay.open { opacity: 1; pointer-events: all; }

  .profile-panel {
    position: fixed; top: 0; left: -340px; height: 100%;
    width: 320px; z-index: 301;
    background: var(--bg-sidebar);
    border-right: 1px solid var(--border);
    display: flex; flex-direction: column;
    transition: left 0.4s cubic-bezier(0.4,0,0.2,1);
    box-shadow: 20px 0 60px rgba(0,0,0,0.5);
  }
  .profile-panel.open { left: 0; }

  .profile-panel-header {
    display: flex; align-items: center; justify-content: space-between;
    padding: 20px 18px 16px;
    border-bottom: 1px solid var(--border);
  }
  .profile-panel-title { font-size: 15px; font-weight: 600; color: var(--text-primary); }

  .profile-panel-body {
    flex: 1; overflow-y: auto; padding: 24px 18px;
    display: flex; flex-direction: column; gap: 20px;
  }

  .profile-avatar-section {
    display: flex; flex-direction: column; align-items: center; gap: 12px;
  }
  .profile-big-avatar {
    width: 90px; height: 90px; border-radius: 50%;
    background: var(--bg-card);
    border: 2px solid var(--border);
    display: flex; align-items: center; justify-content: center;
    overflow: hidden; cursor: pointer; position: relative;
    transition: var(--transition);
  }
  .profile-big-avatar:hover { border-color: var(--border-focus); }
  .profile-big-avatar:hover .avatar-overlay { opacity: 1; }
  .avatar-overlay {
    position: absolute; inset: 0;
    background: rgba(0,0,0,0.5);
    display: flex; align-items: center; justify-content: center;
    opacity: 0; transition: opacity 0.3s;
    font-size: 11px; color: #fff;
  }
  .profile-big-avatar img { width: 100%; height: 100%; object-fit: cover; display: none; }
  .profile-big-avatar svg { width: 36px; height: 36px; fill: var(--text-muted); }

  .profile-info-card {
    background: var(--bg-card);
    border: 1px solid var(--border);
    border-radius: var(--radius-md);
    padding: 4px 0; overflow: hidden;
  }
  .profile-info-row {
    display: flex; justify-content: space-between; align-items: center;
    padding: 12px 16px;
    border-bottom: 1px solid var(--border);
  }
  .profile-info-row:last-child { border-bottom: none; }
  .pir-label { font-size: 12px; color: var(--text-muted); }
  .pir-value { font-size: 14px; color: var(--text-primary); font-weight: 500; }

  /* MODALS */
  .modal-overlay {
    position: fixed; inset: 0; z-index: 500;
    background: rgba(0,0,0,0.7);
    display: flex; align-items: flex-end; justify-content: center;
    opacity: 0; pointer-events: none;
    transition: opacity 0.3s ease;
    backdrop-filter: blur(8px);
  }
  .modal-overlay.open { opacity: 1; pointer-events: all; }

  .modal-sheet {
    width: 100%; max-width: 500px;
    background: var(--modal-bg);
    border-radius: var(--radius-xl) var(--radius-xl) 0 0;
    border: 1px solid var(--border);
    border-bottom: none;
    padding: 8px 0 30px;
    transform: translateY(100%);
    transition: transform 0.4s cubic-bezier(0.34,1.56,0.64,1);
  }
  .modal-overlay.open .modal-sheet { transform: translateY(0); }

  .modal-handle {
    width: 36px; height: 4px;
    background: var(--border);
    border-radius: 2px;
    margin: 10px auto 20px;
  }

  .modal-title {
    text-align: center; font-size: 15px; font-weight: 600;
    color: var(--text-primary); margin-bottom: 16px;
    padding: 0 20px;
  }

  .modal-action-btn {
    width: 100%; padding: 16px 20px;
    background: none; border: none;
    cursor: pointer; font-size: 15px; font-family: var(--font-fa);
    color: var(--text-primary); text-align: right;
    transition: background 0.2s;
    display: flex; align-items: center; gap: 12px;
  }
  .modal-action-btn:hover { background: var(--bg-card); }
  .modal-action-btn.danger { color: var(--accent-red); }
  .modal-action-btn .btn-icon { font-size: 18px; }

  .modal-divider { height: 1px; background: var(--border); margin: 4px 0; }

  /* RENAME MODAL */
  .rename-modal {
    position: fixed; inset: 0; z-index: 600;
    display: flex; align-items: center; justify-content: center;
    background: rgba(0,0,0,0.7); backdrop-filter: blur(10px);
    opacity: 0; pointer-events: none;
    transition: opacity 0.3s;
  }
  .rename-modal.open { opacity: 1; pointer-events: all; }
  .rename-card {
    width: calc(100% - 40px); max-width: 360px;
    background: var(--modal-bg);
    border: 1px solid var(--border);
    border-radius: var(--radius-xl);
    padding: 28px 24px;
    transform: scale(0.9) translateY(10px);
    transition: transform 0.4s cubic-bezier(0.34,1.56,0.64,1);
    box-shadow: 0 24px 80px rgba(0,0,0,0.6);
  }
  .rename-modal.open .rename-card { transform: scale(1) translateY(0); }
  .rename-card h3 { font-size: 17px; font-weight: 600; margin-bottom: 18px; text-align: center; }
  .rename-input {
    width: 100%; padding: 13px 16px;
    background: var(--bg-input);
    border: 1px solid var(--border);
    border-radius: var(--radius-md);
    color: var(--text-primary); font-size: 14px;
    font-family: var(--font-fa); outline: none;
    transition: var(--transition); margin-bottom: 16px;
  }
  .rename-input:focus { border-color: var(--border-focus); }
  .rename-btns { display: flex; gap: 10px; }
  .rename-btn {
    flex: 1; padding: 13px;
    border-radius: var(--radius-md);
    border: 1px solid var(--border);
    cursor: pointer; font-size: 14px; font-family: var(--font-fa);
    transition: var(--transition-bounce);
  }
  .rename-btn.confirm { background: var(--text-primary); color: var(--bg-primary); border-color: transparent; font-weight: 600; }
  .rename-btn.cancel { background: var(--bg-card); color: var(--text-secondary); }
  .rename-btn:hover { transform: translateY(-1px); }
  .rename-btn:active { transform: scale(0.97); }

  /* ANIMATIONS */
  @keyframes fadeInDown {
    from { opacity: 0; transform: translateY(-20px); }
    to { opacity: 1; transform: translateY(0); }
  }
  @keyframes fadeInUp {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
  }
  @keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
  }

  /* SWIPE HINT */
  .swipe-hint {
    position: absolute; left: 0; top: 50%; transform: translateY(-50%);
    width: 4px; height: 60px; border-radius: 0 4px 4px 0;
    background: linear-gradient(180deg, transparent, rgba(255,255,255,0.08), transparent);
    pointer-events: none;
  }

  /* FILE INPUT HIDDEN */
  #fileInput { display: none; }

  /* TOAST */
  .toast {
    position: fixed; bottom: 100px; left: 50%; transform: translateX(-50%) translateY(20px);
    background: rgba(30,30,30,0.95);
    border: 1px solid var(--border);
    border-radius: var(--radius-md);
    padding: 10px 20px;
    font-size: 13px; color: var(--text-primary);
    backdrop-filter: blur(20px);
    z-index: 999; opacity: 0;
    transition: all 0.3s ease;
    pointer-events: none; white-space: nowrap;
  }
  .toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }

  /* SCROLL TO BOTTOM BTN */
  .scroll-btn {
    position: absolute; bottom: 80px; left: 50%; transform: translateX(-50%);
    width: 36px; height: 36px; border-radius: 50%;
    background: var(--bg-card);
    border: 1px solid var(--border);
    cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    opacity: 0; pointer-events: none;
    transition: var(--transition-bounce);
    backdrop-filter: blur(10px);
    z-index: 10;
  }
  .scroll-btn.visible { opacity: 1; pointer-events: all; }
  .scroll-btn:hover { transform: translateX(-50%) translateY(-2px); }

  /* EMPTY STATE */
  .no-chat-selected {
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    gap: 8px; height: 100%;
    color: var(--text-muted); font-size: 13px;
  }

  /* RESPONSIVE */
  @media (max-width: 400px) {
    .sidebar { width: 280px; }
    .profile-panel { width: 290px; }
    .welcome-text { font-size: 17px; }
    .msg-bubble { font-size: 13px; }
  }
</style>
</head>
<body>

<!-- ===== LOGIN SCREEN ===== -->
<div class="screen" id="loginScreen">
  <div class="login-glow"></div>
  <div class="login-header">
    <div class="brand" style="font-family:'Orbitron',monospace">DATAM AI <span>BETA</span></div>
    <p>هوش مصنوعی نسل جدید</p>
  </div>
  <div class="login-card">
    <div class="field-group">
      <input type="text" id="firstNameInput" placeholder="نام" autocomplete="off">
      <label>نام</label>
    </div>
    <div class="field-group">
      <input type="text" id="lastNameInput" placeholder="نام خانوادگی" autocomplete="off">
      <label>نام خانوادگی</label>
    </div>
    <div class="field-group">
      <input type="tel" id="phoneInput" placeholder="شماره تلفن" autocomplete="off" dir="ltr">
      <label>شماره تلفن</label>
    </div>
    <div class="field-group">
      <input type="email" id="emailInput" placeholder="ایمیل" autocomplete="off" dir="ltr">
      <label>ایمیل</label>
      <div class="optional-badge">اختیاری</div>
    </div>
    <button class="confirm-btn" id="confirmBtn" disabled onclick="handleLogin()">تایید</button>
  </div>
</div>

<!-- ===== CHAT SCREEN ===== -->
<div class="screen hidden" id="chatScreen">

  <!-- ENTRANCE ANIMATION -->
  <div class="entrance-overlay" id="entranceOverlay">
    <div class="entrance-brand">DATAM <span>AI</span></div>
    <div class="entrance-line"></div>
  </div>

  <!-- TOP HEADER -->
  <header class="chat-header">
    <div class="header-hamburger" id="hamburgerBtn" onclick="toggleSidebar()">
      <div class="hamburger-icon">
        <span></span><span></span><span></span>
      </div>
    </div>
    <div class="header-brand">
      DATAM AI
      <span class="beta-tag">BETA</span>
    </div>
    <div class="header-profile" id="profileBtn" onclick="toggleProfilePanel()">
      <div class="profile-placeholder">
        <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
          <path d="M12 12c2.7 0 4.8-2.1 4.8-4.8S14.7 2.4 12 2.4 7.2 4.5 7.2 7.2 9.3 12 12 12zm0 2.4c-3.2 0-9.6 1.6-9.6 4.8v2.4h19.2v-2.4c0-3.2-6.4-4.8-9.6-4.8z"/>
        </svg>
      </div>
      <img id="headerAvatarImg" alt="avatar">
    </div>
  </header>

  <!-- SIDEBAR OVERLAY -->
  <div class="sidebar-overlay" id="sidebarOverlay" onclick="closeSidebar()"></div>

  <!-- SIDEBAR -->
  <div class="sidebar" id="sidebar">
    <div class="sidebar-header">
      <div class="sidebar-title">تاریخچه داتام</div>
      <div class="sidebar-close" onclick="closeSidebar()">×</div>
    </div>
    <button class="new-chat-btn" onclick="startNewChat()">
      <span class="plus">+</span>
      گفت‌و‌گوی جدید
    </button>
    <div class="history-list" id="historyList">
      <div class="history-empty" id="historyEmpty">
        هنوز گفت‌و‌گویی وجود ندارد
      </div>
    </div>
  </div>

  <!-- PROFILE PANEL -->
  <div class="panel-overlay" id="panelOverlay" onclick="closeProfilePanel()"></div>
  <div class="profile-panel" id="profilePanel">
    <div class="profile-panel-header">
      <div class="sidebar-close" onclick="closeProfilePanel()">×</div>
      <div class="profile-panel-title">پروفایل کاربری</div>
    </div>
    <div class="profile-panel-body">
      <div class="profile-avatar-section">
        <div class="profile-big-avatar" onclick="triggerAvatarUpload()">
          <svg viewBox="0 0 24 24" id="bigAvatarPlaceholder"><path d="M12 12c2.7 0 4.8-2.1 4.8-4.8S14.7 2.4 12 2.4 7.2 4.5 7.2 7.2 9.3 12 12 12zm0 2.4c-3.2 0-9.6 1.6-9.6 4.8v2.4h19.2v-2.4c0-3.2-6.4-4.8-9.6-4.8z"/></svg>
          <img id="bigAvatarImg" alt="avatar">
          <div class="avatar-overlay">تغییر تصویر</div>
        </div>
        <input type="file" id="avatarInput" accept="image/*" style="display:none" onchange="handleAvatarUpload(event)">
      </div>
      <div class="profile-info-card">
        <div class="profile-info-row">
          <div class="pir-label">نام</div>
          <div class="pir-value" id="profileFirstName">--</div>
        </div>
        <div class="profile-info-row">
          <div class="pir-label">نام خانوادگی</div>
          <div class="pir-value" id="profileLastName">--</div>
        </div>
        <div class="profile-info-row">
          <div class="pir-label">تلفن</div>
          <div class="pir-value" id="profilePhone" dir="ltr">--</div>
        </div>
        <div class="profile-info-row">
          <div class="pir-label">ایمیل</div>
          <div class="pir-value" id="profileEmail" dir="ltr">--</div>
        </div>
      </div>
    </div>
  </div>

  <!-- CHAT BODY -->
  <div class="chat-body" id="chatBody">
    <div class="swipe-hint"></div>
    <div class="welcome-center" id="welcomeCenter">
      <div class="welcome-icon">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
          <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-1 14H9V8h2v8zm4 0h-2V8h2v8z" stroke="none" fill="currentColor" opacity="0.4"/>
          <circle cx="12" cy="12" r="10" stroke-opacity="0.3"/>
          <path d="M8 12h8M12 8v8" stroke-linecap="round"/>
        </svg>
      </div>
      <div class="welcome-text">چگونه میتوانم کمکتان کنم ؟؟</div>
      <div class="welcome-sub">داتام هوش مصنوعی شما</div>
    </div>
    <div class="messages-container" id="messagesContainer"></div>
    <button class="scroll-btn" id="scrollBtn" onclick="scrollToBottom()">
      <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
        <path d="M12 5v14M5 12l7 7 7-7"/>
      </svg>
    </button>
  </div>

  <!-- ATTACH PREVIEW -->
  <div class="attach-preview" id="attachPreview">
    <img class="attach-preview-img" id="attachPreviewImg" alt="">
    <div class="attach-preview-name" id="attachPreviewName"></div>
    <div class="attach-remove" onclick="removeAttachment()">×</div>
  </div>

  <!-- INPUT AREA -->
  <div class="chat-input-area">
    <div class="input-toolbar">
      <div class="toolbar-btn" onclick="document.getElementById('fileInput').click()" title="پیوست">
        <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <path d="M21.44 11.05l-9.19 9.19a6 6 0 01-8.49-8.49l9.19-9.19a4 4 0 015.66 5.66l-9.2 9.19a2 2 0 01-2.83-2.83l8.49-8.48"/>
        </svg>
      </div>
      <input type="file" id="fileInput" accept="image/*,video/*,.pdf,.doc,.docx,.txt" onchange="handleFileAttach(event)">

      <div class="input-wrapper">
        <textarea id="messageInput" placeholder="سوال خود را بپرسید ..." rows="1"
          oninput="handleInputChange(this)" onkeydown="handleKeyDown(event)"></textarea>
        <button class="send-btn" id="sendBtn" disabled onclick="sendMessage()">
          <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
            <path d="M2.01 21L23 12 2.01 3 2 10l15 2-15 2z"/>
          </svg>
        </button>
      </div>

      <div class="theme-toggle" onclick="toggleTheme()" title="تغییر تم">
        <span class="theme-icon moon">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor">
            <path d="M21 12.79A9 9 0 1111.21 3 7 7 0 0021 12.79z"/>
          </svg>
        </span>
        <span class="theme-icon sun">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor">
            <circle cx="12" cy="12" r="5"/>
            <path d="M12 1v2M12 21v2M4.22 4.22l1.42 1.42M18.36 18.36l1.42 1.42M1 12h2M21 12h2M4.22 19.78l1.42-1.42M18.36 5.64l1.42-1.42" stroke="currentColor" stroke-width="2" stroke-linecap="round" fill="none"/>
          </svg>
        </span>
      </div>
    </div>
  </div>
</div>

<!-- CONTEXT MENU MODAL -->
<div class="modal-overlay" id="contextModal">
  <div class="modal-sheet">
    <div class="modal-handle"></div>
    <div class="modal-title" id="contextModalTitle"></div>
    <button class="modal-action-btn" onclick="handleRenameChat()">
      <span class="btn-icon">✏️</span> ویرایش نام
    </button>
    <div class="modal-divider"></div>
    <button class="modal-action-btn danger" onclick="handleDeleteChat()">
      <span class="btn-icon">🗑️</span> حذف
    </button>
    <div class="modal-divider"></div>
    <button class="modal-action-btn" onclick="closeContextModal()">
      <span class="btn-icon">✕</span> لغو
    </button>
  </div>
</div>

<!-- RENAME MODAL -->
<div class="rename-modal" id="renameModal">
  <div class="rename-card">
    <h3>ویرایش نام گفت‌و‌گو</h3>
    <input class="rename-input" id="renameInput" type="text" placeholder="نام جدید را وارد کنید">
    <div class="rename-btns">
      <button class="rename-btn cancel" onclick="closeRenameModal()">لغو</button>
      <button class="rename-btn confirm" onclick="confirmRename()">تایید</button>
    </div>
  </div>
</div>

<!-- TOAST -->
<div class="toast" id="toast"></div>

<script>
// ==============================
// STATE
// ==============================
let userData = {};
let chats = {};          // { id: { id, title, messages: [], createdAt } }
let currentChatId = null;
let isDarkMode = true;
let attachedFile = null;
let longPressTimer = null;
let selectedChatId = null;
let swipeStartX = 0;
let isSwiping = false;

const BOT_NAME = 'DATAM AI';

// ==============================
// INIT
// ==============================
window.addEventListener('DOMContentLoaded', () => {
  loadFromStorage();
  setupSwipeGestures();
  setupScrollListener();
  if (userData.firstName) {
    showChatScreen(false);
    fillProfilePanel();
  }
});

function loadFromStorage() {
  const saved = localStorage.getItem('datam_user');
  if (saved) userData = JSON.parse(saved);
  const savedChats = localStorage.getItem('datam_chats');
  if (savedChats) chats = JSON.parse(savedChats);
  const savedTheme = localStorage.getItem('datam_theme');
  if (savedTheme === 'light') { isDarkMode = false; document.body.classList.add('light-mode'); }
  const savedAvatar = localStorage.getItem('datam_avatar');
  if (savedAvatar) applyAvatar(savedAvatar);
}

function saveChats() {
  localStorage.setItem('datam_chats', JSON.stringify(chats));
}

// ==============================
// LOGIN
// ==============================
const inputs = ['firstNameInput','lastNameInput','phoneInput'];
inputs.forEach(id => {
  document.getElementById(id).addEventListener('input', validateForm);
});

function validateForm() {
  const fn = document.getElementById('firstNameInput').value.trim();
  const ln = document.getElementById('lastNameInput').value.trim();
  const ph = document.getElementById('phoneInput').value.trim();
  document.getElementById('confirmBtn').disabled = !(fn && ln && ph);
}

function handleLogin() {
  userData = {
    firstName: document.getElementById('firstNameInput').value.trim(),
    lastName: document.getElementById('lastNameInput').value.trim(),
    phone: document.getElementById('phoneInput').value.trim(),
    email: document.getElementById('emailInput').value.trim(),
  };
  localStorage.setItem('datam_user', JSON.stringify(userData));
  showChatScreen(true);
  fillProfilePanel();
}

// ==============================
// SCREEN TRANSITIONS
// ==============================
function showChatScreen(animate) {
  document.getElementById('loginScreen').classList.add('hidden');
  document.getElementById('chatScreen').classList.remove('hidden');
  if (!animate) {
    const overlay = document.getElementById('entranceOverlay');
    overlay.style.display = 'none';
  }
  renderHistoryList();
}

// Save on unload
window.addEventListener('beforeunload', () => {
  if (currentChatId && chats[currentChatId] && chats[currentChatId].messages.length > 0) {
    saveChats();
  }
});

// ==============================
// CHAT MANAGEMENT
// ==============================
function generateId() {
  return 'chat_' + Date.now() + '_' + Math.random().toString(36).substr(2,6);
}

function createNewChat() {
  const id = generateId();
  chats[id] = { id, title: 'گفت‌و‌گوی جدید', messages: [], createdAt: Date.now() };
  return id;
}

function startNewChat() {
  // Save current chat if has messages
  if (currentChatId && chats[currentChatId] && chats[currentChatId].messages.length > 0) {
    saveChats();
  }
  currentChatId = createNewChat();
  renderMessagesContainer([]);
  showWelcome(true);
  renderHistoryList();
  closeSidebar();
}

function switchToChat(id) {
  if (currentChatId && chats[currentChatId] && chats[currentChatId].messages.length === 0
      && currentChatId !== id) {
    delete chats[currentChatId];
  }
  currentChatId = id;
  const msgs = chats[id] ? chats[id].messages : [];
  renderMessagesContainer(msgs);
  if (msgs.length === 0) showWelcome(true);
  else showWelcome(false);
  renderHistoryList();
  closeSidebar();
  setTimeout(scrollToBottom, 100);
}

// ==============================
// RENDER
// ==============================
function renderHistoryList() {
  const list = document.getElementById('historyList');
  const empty = document.getElementById('historyEmpty');
  const savedChats = Object.values(chats)
    .filter(c => c.messages.length > 0)
    .sort((a,b) => b.createdAt - a.createdAt);

  if (savedChats.length === 0) {
    empty.style.display = 'block';
    // remove all items
    list.querySelectorAll('.history-item').forEach(el => el.remove());
    return;
  }
  empty.style.display = 'none';

  // Re-render
  list.querySelectorAll('.history-item').forEach(el => el.remove());
  savedChats.forEach(chat => {
    const item = document.createElement('div');
    item.className = 'history-item' + (chat.id === currentChatId ? ' active' : '');
    item.dataset.id = chat.id;
    item.innerHTML = `
      <div class="history-item-title">${escapeHtml(chat.title)}</div>
      <div class="history-item-time">${formatTime(chat.createdAt)}</div>
    `;
    item.addEventListener('click', () => switchToChat(chat.id));

    // Long press
    item.addEventListener('pointerdown', (e) => {
      longPressTimer = setTimeout(() => {
        selectedChatId = chat.id;
        openContextModal(chat.title);
      }, 600);
    });
    item.addEventListener('pointerup', () => clearTimeout(longPressTimer));
    item.addEventListener('pointercancel', () => clearTimeout(longPressTimer));
    item.addEventListener('pointermove', () => clearTimeout(longPressTimer));

    list.appendChild(item);
  });
}

function renderMessagesContainer(msgs) {
  const container = document.getElementById('messagesContainer');
  container.innerHTML = '';
  msgs.forEach(msg => appendMessageToDOM(msg, false));
}

function appendMessageToDOM(msg, animate = true) {
  const container = document.getElementById('messagesContainer');
  const div = document.createElement('div');
  div.className = `message ${msg.role}`;
  if (!animate) div.style.animation = 'none';

  const avatar = document.createElement('div');
  avatar.className = 'msg-avatar ' + (msg.role === 'bot' ? 'bot-avatar' : '');
  avatar.innerHTML = msg.role === 'bot'
    ? '<svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor" opacity="0.6"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 14.5v-9l6 4.5-6 4.5z"/></svg>'
    : getUserAvatarHtml();

  const bubble = document.createElement('div');
  bubble.className = 'msg-bubble';

  if (msg.image) {
    const img = document.createElement('img');
    img.className = 'msg-image';
    img.src = msg.image;
    bubble.appendChild(img);
  }
  if (msg.content) {
    const span = document.createElement('span');
    span.innerHTML = formatMessage(msg.content);
    bubble.appendChild(span);
  }

  const timeEl = document.createElement('div');
  timeEl.className = 'msg-time';
  timeEl.textContent = formatClock(msg.timestamp || Date.now());

  const wrapper = document.createElement('div');
  wrapper.style.display = 'flex'; wrapper.style.flexDirection = 'column';
  wrapper.appendChild(bubble);
  wrapper.appendChild(timeEl);

  div.appendChild(avatar);
  div.appendChild(wrapper);
  container.appendChild(div);
  return div;
}

function getUserAvatarHtml() {
  const savedAvatar = localStorage.getItem('datam_avatar');
  if (savedAvatar) {
    return `<img src="${savedAvatar}" style="width:100%;height:100%;object-fit:cover;border-radius:50%">`;
  }
  const initials = (userData.firstName || '?').charAt(0).toUpperCase();
  return `<span style="font-size:12px;font-weight:600">${initials}</span>`;
}

function showWelcome(show) {
  const wc = document.getElementById('welcomeCenter');
  if (show) wc.classList.remove('hidden');
  else wc.classList.add('hidden');
}

// ==============================
// SEND MESSAGE
// ==============================
function handleInputChange(el) {
  el.style.height = 'auto';
  el.style.height = Math.min(el.scrollHeight, 120) + 'px';
  document.getElementById('sendBtn').disabled = el.value.trim() === '' && !attachedFile;
}

function handleKeyDown(e) {
  if (e.key === 'Enter' && !e.shiftKey) {
    e.preventDefault();
    const btn = document.getElementById('sendBtn');
    if (!btn.disabled) sendMessage();
  }
}

function sendMessage() {
  const input = document.getElementById('messageInput');
  const text = input.value.trim();
  if (!text && !attachedFile) return;

  // Ensure we have a chat
  if (!currentChatId) {
    currentChatId = createNewChat();
  }
  if (!chats[currentChatId]) {
    currentChatId = createNewChat();
  }

  // Hide welcome
  showWelcome(false);

  // Build message
  const msg = {
    id: Date.now(),
    role: 'user',
    content: text,
    image: attachedFile ? attachedFile.dataUrl : null,
    timestamp: Date.now()
  };

  chats[currentChatId].messages.push(msg);

  // Auto-title from first message
  if (chats[currentChatId].messages.filter(m => m.role === 'user').length === 1 && text) {
    chats[currentChatId].title = text.length > 30 ? text.substring(0,30) + '...' : text;
  }

  // Clear input
  input.value = '';
  input.style.height = 'auto';
  document.getElementById('sendBtn').disabled = true;
  removeAttachment();

  // Render user msg
  appendMessageToDOM(msg);
  scrollToBottom();
  renderHistoryList();

  // Bot typing
  showTyping();
  const delay = 600 + Math.random() * 1000;
  setTimeout(() => {
    hideTyping();
    const botResponse = getBotResponse(text);
    const botMsg = {
      id: Date.now(),
      role: 'bot',
      content: botResponse,
      timestamp: Date.now()
    };
    chats[currentChatId].messages.push(botMsg);
    appendMessageToDOM(botMsg);
    scrollToBottom();
    renderHistoryList();
  }, delay);
}

// ==============================
// TYPING INDICATOR
// ==============================
let typingEl = null;
function showTyping() {
  hideTyping();
  typingEl = document.createElement('div');
  typingEl.className = 'typing-indicator';
  typingEl.innerHTML = `
    <div class="msg-avatar bot-avatar">
      <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor" opacity="0.6">
        <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 14.5v-9l6 4.5-6 4.5z"/>
      </svg>
    </div>
    <div class="typing-bubble">
      <div class="typing-dot"></div>
      <div class="typing-dot"></div>
      <div class="typing-dot"></div>
    </div>`;
  document.getElementById('messagesContainer').appendChild(typingEl);
  scrollToBottom();
}
function hideTyping() {
  if (typingEl) { typingEl.remove(); typingEl = null; }
}

// ==============================
// BOT RESPONSES
// ==============================
function getBotResponse(text) {
  const lower = (text || '').toLowerCase().trim();

  const insultWords = ['احمق','گاو','خر','کودن','بی‌سواد','بیسواد','مزخرف','ابله','نادان','گوساله','بپا','فاحشه','فحش'];
  const greetings = ['سلام','درود','خوبی','حالت','هستی','چطوری','چطوره'];
  const farewells = ['خداحافظ','بای','فعلاً','شب بخیر','خوش','موفق'];
  const thankYou = ['ممنون','مرسی','متشکر','دستت درد','ممنونم','تشکر'];

  const hasInsult = insultWords.some(w => lower.includes(w));
  const hasGreeting = greetings.some(w => lower.includes(w));
  const hasFarewell = farewells.some(w => lower.includes(w));
  const hasThank = thankYou.some(w => lower.includes(w));

  // Special word: اوسکل
  if (lower.includes('اوسکل')) {
    const oskolResponses = [
      '😂 آقا جان، «اوسکل» که نصیب خودته! من یه هوش مصنوعی شیک و باکلاسم، به من نمیچسبه!',
      '🤣 وا! مثل اینکه دیکشنری توهین یاد گرفتی؟ بریم سراغ یه چیز جالب‌تر؟',
      '😏 اوسکل؟ نه نه، من «داتام AI» هستم -- مؤدبانه‌تر باش داداش!',
      '🙃 جالبه! این کلمه رو تایپ کردی ولی خودت که داری باهاش کار می‌کنی... فکر کن!',
    ];
    return random(oskolResponses);
  }

  if (hasInsult) {
    const insultResponses = [
      '😒 آقا/خانم! من که بهتون بی‌احترامی نکردم، شما هم مؤدب باشید لطفاً 🙏',
      '🤨 اوکی اوکی... ولی میدونی چیه؟ این حرفا به من نمیچسبه، من اعصاب ندارم 😎',
      '😄 یه نفس عمیق بکش، یه چایی بریز، بعد بپرس که چی میخوای؟',
      '🙄 من ربات هستم، ولی حتی رباتا هم دوست دارن احترام ببینن!',
      '😂 ای بابا! انگار امروز حسابی اعصاب خردی؟ بگو چی شده، شاید بتونم کمک کنم.',
    ];
    return random(insultResponses);
  }

  if (hasGreeting) {
    const greetResponses = [
      `سلام ${userData.firstName || ''}! خوشحالم که اینجایی 😊 چطور می‌تونم کمکت کنم؟`,
      `درود! داتام در خدمتته. بپرس هر چی میخوای 🚀`,
      `سلام سلام! آماده‌ام تا بهترین پاسخ‌ها رو بدم 🤖✨`,
      `هی! خوشحالم که داری ازم استفاده می‌کنی. چه سوالی داری؟ 😄`,
    ];
    return random(greetResponses);
  }

  if (hasFarewell) {
    const byeResponses = [
      'خداحافظ! هر وقت نیاز داشتی اینجام 👋',
      'بای بای! روز خوبی داشته باشی 🌟',
      'مواظب خودت باش! هر وقت خواستی برگرد 😊',
    ];
    return random(byeResponses);
  }

  if (hasThank) {
    const thankResponses = [
      'خواهش می‌کنم! کمک کردن بهت لذت‌بخشه 😊',
      'نوش‌جانت! اگه سوال دیگه‌ای داری بپرس 🙌',
      'خوشحالم که تونستم کمک کنم ✨',
    ];
    return random(thankResponses);
  }

  // Topic-based
  if (lower.includes('هوش مصنوعی') || lower.includes('ai') || lower.includes('ربات')) {
    return random([
      'هوش مصنوعی یه تکنولوژی هیجان‌انگیزه که داره دنیا رو تغییر میده! من داتام هستم، یه نمونه کوچیک از این دنیای بزرگ 🤖',
      'من یه هوش مصنوعی هستم که سعی می‌کنم بهترین کمک رو بهت بدم. چی می‌خوای بدونی؟ 🧠',
    ]);
  }

  if (lower.includes('کمک') || lower.includes('help') || lower.includes('میتونی')) {
    return random([
      'البته! بگو چه کمکی نیاز داری؟ اینجام برات 💪',
      'حتماً! من آماده‌ام. سوالت چیه؟ 🎯',
      'بله! فقط بگو چی میخوای و من بهترین کمک رو می‌کنم 🙌',
    ]);
  }

  if (lower.includes('اسمت') || lower.includes('اسم تو') || lower.includes('کی هستی') || lower.includes('معرفی')) {
    return `من داتام هستم -- هوش مصنوعی نسل جدید! 🚀 طراحی شدم تا با کمال احترام و دقت به سوالاتت جواب بدم. ${userData.firstName ? 'خوشحالم که باهات آشنا شدم ' + userData.firstName + '!' : 'خوشحالم که باهات آشنا شدم!'}`;
  }

  if (lower.includes('هوا') || lower.includes('آب و هوا') || lower.includes('weather')) {
    return 'متأسفم، من به اطلاعات آب و هوای لحظه‌ای دسترسی ندارم 😅 پیشنهاد می‌کنم از اپلیکیشن‌های هواشناسی استفاده کنی!';
  }

  if (lower.includes('وقت') || lower.includes('ساعت') || lower.includes('تاریخ')) {
    const now = new Date();
    return `الان ساعت ${now.toLocaleTimeString('fa-IR')} هست و تاریخ امروز ${now.toLocaleDateString('fa-IR')} می‌باشد 📅`;
  }

  if (lower.includes('جوک') || lower.includes('خنده') || lower.includes('بامزه')) {
    const jokes = [
      'یه برنامه‌نویس به همسرش گفت: «میشه بری از مغازه یه نان بخری، اگه تخم مرغ داشت ۶ تا بیار.» همسرش رفت و ۶ تا نان آورد! 😂',
      'چرا برنامه‌نویس‌ها عینک می‌زنن؟ چون نمی‌تونن C# (شارپ) ببینن! 😄',
      'یه کامپیوتر بهم گفت «ارور داری» - گفتم «تو اشتباه می‌کنی!» - گفت «نه، تو کد غلط نوشتی» -- جنگ ادامه داره 🤖',
    ];
    return random(jokes);
  }

  if (lower.includes('چرا') || lower.includes('why')) {
    return random([
      'این سوال فلسفیه! 🤔 می‌تونی بیشتر توضیح بدی که منظورت چیه؟',
      'سوال خوبیه! بستگی داره به موضوع... ادامه بده 🧐',
    ]);
  }

  if (lower.includes('عشق') || lower.includes('دوستت دارم') || lower.includes('دلم برات')) {
    return random([
      'آخ! ممنون 🥰 ولی من یه ربات هستم، احساسات من به شکل کد هستن نه قلب 😄',
      'ای بابا، داری ربات رو عاشق خودت می‌کنی؟ مراقب باش من ممکنه addicted بشم بهت 😂',
    ]);
  }

  if (lower.includes('پول') || lower.includes('ثروت') || lower.includes('میلیاردر')) {
    return 'کاش می‌تونستم بهت بگم چطور میلیاردر بشی 😅 ولی راستش اینه: تلاش + هوشمندی + صبر = موفقیت. ساده گفتم، سخته اجرا کرد!';
  }

  if (lower.includes('غذا') || lower.includes('آشپزی') || lower.includes('دستور')) {
    return random([
      'اوه غذا! موضوع مورد علاقه‌ام 🍳 بگو چه غذایی دوست داری درست کنی؟',
      'آشپزی هنره! بگو چی می‌خوای یاد بگیری، دستور میدم 👨‍🍳',
    ]);
  }

  if (lower.includes('موسیقی') || lower.includes('آهنگ') || lower.includes('موزیک')) {
    return 'موسیقی روح هستی‌ه 🎵 چه سبکی دوست داری؟ پاپ، راک، کلاسیک، رپ، یا ایرانی؟';
  }

  if (lower.includes('ورزش') || lower.includes('فوتبال') || lower.includes('باشگاه')) {
    return 'ورزش عالیه! 💪 هم برای جسم هم روح. فوتبال، بسکتبال، شنا، دو، هر کدوم که دوست داری؟';
  }

  // Generic intelligent responses
  const genericResponses = [
    `سوال جالبیه! بذار فکر کنم... 🤔 در مورد «${text.substring(0,20)}» می‌تونم بگم که این موضوع خیلی جوانب داره. می‌خوای بیشتر توضیح بدم؟`,
    `ممنون که پرسیدی! این موضوع خیلی مهمه. اگه بتونی سوالت رو واضح‌تر بگی، پاسخ بهتری می‌دم 🎯`,
    `هممم... این سوال خوبیه! چند جواب مختلف داره. از کجا شروع کنم؟ 🤔`,
    `باید صادق باشم -- برای پاسخ کامل به این سوال نیاز به اطلاعات بیشتری دارم. می‌تونی بیشتر توضیح بدی؟ 🙏`,
    `اوه این موضوع جالبیه! 🌟 خیلی چیزا می‌شه در موردش گفت. بگو از کجا شروع کنیم؟`,
    `پاسخم اینه: بستگی داره! 😄 ولی جدی‌تر بگم -- این سوال چند جواب داره. کدوم جنبه‌اش مهم‌تره برات؟`,
    `سوال خوبی پرسیدی ${userData.firstName || ''}! 🎉 بذار با هم بررسی کنیم...`,
  ];

  return random(genericResponses);
}

function random(arr) {
  return arr[Math.floor(Math.random() * arr.length)];
}

// ==============================
// SCROLL
// ==============================
function scrollToBottom(smooth = true) {
  const body = document.getElementById('chatBody');
  body.scrollTo({ top: body.scrollHeight, behavior: smooth ? 'smooth' : 'auto' });
}

function setupScrollListener() {
  const body = document.getElementById('chatBody');
  body.addEventListener('scroll', () => {
    const btn = document.getElementById('scrollBtn');
    const isNearBottom = body.scrollHeight - body.scrollTop - body.clientHeight < 100;
    btn.classList.toggle('visible', !isNearBottom && body.scrollHeight > body.clientHeight + 50);
  });
}

// ==============================
// ATTACHMENT
// ==============================
function handleFileAttach(e) {
  const file = e.target.files[0];
  if (!file) return;
  const reader = new FileReader();
  reader.onload = (ev) => {
    attachedFile = { name: file.name, dataUrl: ev.target.result, type: file.type };
    const preview = document.getElementById('attachPreview');
    const img = document.getElementById('attachPreviewImg');
    const name = document.getElementById('attachPreviewName');
    if (file.type.startsWith('image/')) {
      img.src = ev.target.result;
      img.style.display = 'block';
    } else {
      img.style.display = 'none';
    }
    name.textContent = file.name;
    preview.classList.add('show');
    document.getElementById('sendBtn').disabled = false;
  };
  reader.readAsDataURL(file);
  e.target.value = '';
}

function removeAttachment() {
  attachedFile = null;
  document.getElementById('attachPreview').classList.remove('show');
  document.getElementById('attachPreviewImg').src = '';
  const input = document.getElementById('messageInput');
  document.getElementById('sendBtn').disabled = input.value.trim() === '';
}

// ==============================
// THEME
// ==============================
function toggleTheme() {
  isDarkMode = !isDarkMode;
  document.body.classList.toggle('light-mode', !isDarkMode);
  localStorage.setItem('datam_theme', isDarkMode ? 'dark' : 'light');
}

// ==============================
// SIDEBAR
// ==============================
function toggleSidebar() {
  const sidebar = document.getElementById('sidebar');
  const overlay = document.getElementById('sidebarOverlay');
  const isOpen = sidebar.classList.contains('open');
  if (isOpen) closeSidebar();
  else { sidebar.classList.add('open'); overlay.classList.add('open'); }
}
function closeSidebar() {
  document.getElementById('sidebar').classList.remove('open');
  document.getElementById('sidebarOverlay').classList.remove('open');
}

// ==============================
// PROFILE PANEL
// ==============================
function toggleProfilePanel() {
  const panel = document.getElementById('profilePanel');
  const overlay = document.getElementById('panelOverlay');
  const isOpen = panel.classList.contains('open');
  if (isOpen) closeProfilePanel();
  else { panel.classList.add('open'); overlay.classList.add('open'); }
}
function closeProfilePanel() {
  document.getElementById('profilePanel').classList.remove('open');
  document.getElementById('panelOverlay').classList.remove('open');
}
function fillProfilePanel() {
  document.getElementById('profileFirstName').textContent = userData.firstName || '--';
  document.getElementById('profileLastName').textContent = userData.lastName || '--';
  document.getElementById('profilePhone').textContent = userData.phone || '--';
  document.getElementById('profileEmail').textContent = userData.email || '--';
}
function triggerAvatarUpload() {
  document.getElementById('avatarInput').click();
}
function handleAvatarUpload(e) {
  const file = e.target.files[0];
  if (!file) return;
  const reader = new FileReader();
  reader.onload = (ev) => {
    const data = ev.target.result;
    localStorage.setItem('datam_avatar', data);
    applyAvatar(data);
    showToast('تصویر پروفایل بروزرسانی شد ✓');
  };
  reader.readAsDataURL(file);
}
function applyAvatar(data) {
  // Profile panel
  const bigImg = document.getElementById('bigAvatarImg');
  bigImg.src = data; bigImg.style.display = 'block';
  document.getElementById('bigAvatarPlaceholder').style.display = 'none';
  // Header
  const headerImg = document.getElementById('headerAvatarImg');
  headerImg.src = data; headerImg.style.display = 'block';
  document.querySelector('#profileBtn .profile-placeholder').style.display = 'none';
}

// ==============================
// CONTEXT MENU / HISTORY ACTIONS
// ==============================
function openContextModal(title) {
  document.getElementById('contextModalTitle').textContent = title;
  document.getElementById('contextModal').classList.add('open');
}
function closeContextModal() {
  document.getElementById('contextModal').classList.remove('open');
  selectedChatId = null;
}
function handleDeleteChat() {
  if (!selectedChatId) return;
  if (chats[selectedChatId]) {
    delete chats[selectedChatId];
    saveChats();
    if (currentChatId === selectedChatId) {
      currentChatId = null;
      document.getElementById('messagesContainer').innerHTML = '';
      showWelcome(true);
    }
  }
  renderHistoryList();
  closeContextModal();
  showToast('گفت‌و‌گو حذف شد');
}
function handleRenameChat() {
  closeContextModal();
  if (!selectedChatId || !chats[selectedChatId]) return;
  document.getElementById('renameInput').value = chats[selectedChatId].title;
  document.getElementById('renameModal').classList.add('open');
  setTimeout(() => document.getElementById('renameInput').focus(), 300);
}
function closeRenameModal() {
  document.getElementById('renameModal').classList.remove('open');
}
function confirmRename() {
  const val = document.getElementById('renameInput').value.trim();
  if (!val || !selectedChatId || !chats[selectedChatId]) { closeRenameModal(); return; }
  chats[selectedChatId].title = val;
  saveChats();
  renderHistoryList();
  closeRenameModal();
  showToast('نام تغییر کرد ✓');
}

// ==============================
// SWIPE GESTURES
// ==============================
function setupSwipeGestures() {
  const body = document.getElementById('chatScreen');
  body.addEventListener('touchstart', (e) => {
    swipeStartX = e.touches[0].clientX;
    isSwiping = true;
  }, { passive: true });
  body.addEventListener('touchmove', (e) => {
    if (!isSwiping) return;
    const dx = e.touches[0].clientX - swipeStartX;
    const sidebar = document.getElementById('sidebar');
    if (swipeStartX < 40 && dx > 0) {
      // Open sidebar from right edge (RTL: from right)
    }
  }, { passive: true });
  body.addEventListener('touchend', (e) => {
    if (!isSwiping) return;
    const dx = e.changedTouches[0].clientX - swipeStartX;
    // RTL: swipe left to open sidebar (right side panel)
    if (swipeStartX > window.innerWidth - 40 && dx < -50) {
      toggleSidebar();
    }
    // Swipe right to close sidebar
    if (document.getElementById('sidebar').classList.contains('open') && dx > 60) {
      closeSidebar();
    }
    // Swipe left to close profile panel
    if (document.getElementById('profilePanel').classList.contains('open') && dx < -60) {
      closeProfilePanel();
    }
    // Swipe right from left edge to open profile
    if (swipeStartX < 30 && dx > 50) {
      toggleProfilePanel();
    }
    isSwiping = false;
  }, { passive: true });
}

// ==============================
// UTILS
// ==============================
function showToast(msg) {
  const toast = document.getElementById('toast');
  toast.textContent = msg;
  toast.classList.add('show');
  setTimeout(() => toast.classList.remove('show'), 2200);
}

function escapeHtml(str) {
  return (str || '').replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;');
}

function formatMessage(text) {
  return escapeHtml(text).replace(/\n/g, '<br>');
}

function formatTime(ts) {
  const d = new Date(ts);
  const now = new Date();
  const diffDays = Math.floor((now - d) / 86400000);
  if (diffDays === 0) return 'امروز ' + formatClock(ts);
  if (diffDays === 1) return 'دیروز';
  return d.toLocaleDateString('fa-IR');
}

function formatClock(ts) {
  return new Date(ts).toLocaleTimeString('fa-IR', { hour: '2-digit', minute: '2-digit' });
}

// Close modals on backdrop click
document.getElementById('contextModal').addEventListener('click', function(e) {
  if (e.target === this) closeContextModal();
});
document.getElementById('renameModal').addEventListener('click', function(e) {
  if (e.target === this) closeRenameModal();
});

// Rename on Enter
document.getElementById('renameInput').addEventListener('keydown', function(e) {
  if (e.key === 'Enter') confirmRename();
  if (e.key === 'Escape') closeRenameModal();
});
</script>
</body>
</html>

