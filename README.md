[2026.html](https://github.com/user-attachments/files/36605312/2026.html)
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>2026 우리 가족 추억 앨범</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Jua&display=swap" rel="stylesheet" />
  <style>
    :root {
      --cream: #FAF6F0;
      --beige: #F1E6D3;
      --sand: #F5ECDC;
      --yellow: #FBF0CC;
      --wine: #6B2D31;
      --wine-dark: #512024;
      --gold: #C49A45;
      --ink: #2D2A26;
      --muted: #6E655D;
      --border: #E2D2B8;
    }

    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      min-height: 100%;
    }

    body {
      font-family: 'Jua', 'Apple SD Gothic Neo', sans-serif;
      background: var(--cream);
      color: var(--ink);
      line-height: 1.5;
      overflow-x: hidden;
    }

    button, input, textarea, select {
      font-family: inherit;
    }

    button {
      cursor: pointer;
      border: 0;
      color: inherit;
      background: none;
    }

    button:focus-visible,
    input:focus-visible,
    textarea:focus-visible,
    select:focus-visible {
      outline: 3px solid var(--gold);
      outline-offset: 2px;
    }

    .screen {
      display: none;
      min-height: 100vh;
    }

    .screen.on {
      display: block;
    }

    .sp {
      position: absolute;
      color: var(--gold);
      pointer-events: none;
      opacity: 0.78;
    }

    .btn {
      background: var(--wine);
      color: #fff;
      padding: 0.65em 1.7em;
      border-radius: 999px;
      font-size: 1.05rem;
      box-shadow: 0 4px 14px rgba(107, 45, 49, 0.25);
      transition: transform 0.15s ease, background-color 0.15s ease;
    }

    .btn:hover:not(:disabled) {
      background: var(--wine-dark);
      transform: translateY(-1px);
    }

    .btn:disabled {
      opacity: 0.42;
      cursor: not-allowed;
    }

    .btn.ghost {
      background: transparent;
      color: var(--wine);
      border: 2px solid var(--wine);
      box-shadow: none;
    }

    /* 1. 첫 진입 멤버 선택 */
    #who.on {
      display: grid;
      place-items: center;
      text-align: center;
      padding: 24px;
      position: relative;
      background: radial-gradient(circle at top, #FFFDF9 0%, var(--cream) 65%, var(--beige) 100%);
    }

    #who h1 {
      font-size: clamp(1.5rem, 3.8vw, 2.2rem);
      margin-bottom: 24px;
    }

    .members {
      display: grid;
      grid-template-columns: repeat(4, minmax(96px, 1fr));
      gap: 14px;
      max-width: 580px;
      margin: 0 auto 22px;
    }

    .mem {
      background: #fff;
      border-radius: 22px;
      padding: 16px 8px 14px;
      box-shadow: 0 4px 14px rgba(107, 45, 49, 0.1);
      border: 3px solid transparent;
      font-size: 1.05rem;
      transition: transform 0.18s ease, border-color 0.18s ease, background-color 0.18s ease;
    }

    .mem[aria-pressed="true"] {
      border-color: var(--gold);
      background: #FFF9E8;
      transform: translateY(-4px);
    }

    .av {
      width: 64px;
      height: 64px;
      border-radius: 50%;
      margin: 0 auto 8px;
      display: grid;
      place-items: center;
      font-size: 2rem;
      box-shadow: inset 0 0 0 2px rgba(255, 255, 255, 0.75);
    }

    .agebox {
      margin-bottom: 22px;
      font-size: 1.05rem;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
    }

    .agebox input {
      width: 84px;
      font-size: 1.1rem;
      padding: 6px 10px;
      border-radius: 12px;
      border: 2px solid rgba(196, 154, 69, 0.65);
      text-align: center;
      background: #fff;
      color: var(--ink);
    }

    /* 2. 인트로 애니메이션 */
    #intro {
      background: linear-gradient(160deg, #EBDCC4 0%, var(--beige) 55%, #E3D0B2 100%);
      position: relative;
      overflow: hidden;
    }

    #intro.on {
      display: grid;
      place-items: center;
      text-align: center;
      padding: 24px;
    }

    .tx {
      position: absolute;
      left: 6%;
      right: 6%;
      font-size: clamp(2rem, 5.8vw, 3.6rem);
      opacity: 0;
      line-height: 1.38;
      color: #fff;
      text-shadow: 0 6px 24px rgba(107, 45, 49, 0.36), 0 2px 6px rgba(45, 42, 38, 0.25);
      pointer-events: none;
    }

    .tx.show {
      animation: rise 1.15s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    .tx.hide {
      animation: out 0.95s ease forwards;
    }

    @keyframes rise {
      from { opacity: 0; transform: translateY(28px); }
      to { opacity: 1; transform: translateY(0); }
    }

    @keyframes out {
      from { opacity: 1; transform: translateY(0); }
      to { opacity: 0; transform: translateY(-14px); }
    }

    .pill {
      position: absolute;
      opacity: 0;
      pointer-events: none;
      background: var(--wine);
      color: #fff;
      font-size: 1.35rem;
      padding: 0.62em 2.5em;
      border-radius: 999px;
      box-shadow: 0 10px 28px rgba(107, 45, 49, 0.34);
      display: inline-flex;
      gap: 0.55em;
      align-items: center;
    }

    .pill.show {
      opacity: 1;
      pointer-events: auto;
      animation: rise 0.95s cubic-bezier(0.22, 1, 0.36, 1) both;
    }

    #skip {
      position: absolute;
      right: 18px;
      bottom: 18px;
      color: var(--wine);
      padding: 7px 16px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.78);
      border: 1px solid rgba(196, 154, 69, 0.6);
    }

    /* 3. 메인 앨범 */
    #main {
      background: linear-gradient(180deg, var(--beige) 0%, #F6EEDF 340px, var(--cream) 720px);
      position: relative;
    }

    .wrap {
      max-width: 1000px;
      margin: 0 auto;
      padding: 0 18px;
    }

    .top {
      padding-top: 20px;
      display: grid;
      grid-template-columns: 1fr auto 1fr;
      align-items: center;
      gap: 12px;
    }

    .top-title { justify-self: start; }
    .top h1 { font-size: clamp(1.35rem, 2.8vw, 1.85rem); }

    .cdline {
      font-size: clamp(1.2rem, 3vw, 1.9rem);
      text-align: center;
      justify-self: center;
      color: var(--ink);
      letter-spacing: 0.02em;
      padding: 8px 22px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.85);
      border: 2px solid rgba(196, 154, 69, 0.55);
      box-shadow: 0 6px 18px rgba(107, 45, 49, 0.1);
      white-space: nowrap;
    }

    .cdline b {
      color: var(--wine);
      font-weight: 400;
      font-variant-numeric: tabular-nums;
    }

    .top-actions {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      align-items: center;
      justify-self: end;
    }

    .user-chip {
      font-size: 0.88rem;
      padding: 6px 12px;
      border-radius: 999px;
      background: var(--yellow);
      border: 1px solid rgba(196, 154, 69, 0.65);
    }

    .mini {
      font-size: 0.88rem;
      color: var(--wine);
      padding: 6px 13px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.86);
      border: 1px solid rgba(196, 154, 69, 0.55);
    }

    .bn {
      margin: 14px 0 4px;
      background: rgba(233, 220, 195, 0.78);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 12px 16px;
      text-align: center;
      font-size: 1.05rem;
      color: var(--wine);
    }

    .tabs {
      padding: 16px 0;
      display: flex;
      gap: 8px;
      overflow-x: auto;
      justify-content: flex-start;
      scrollbar-width: none;
    }

    @media (min-width: 640px) {
      .tabs { justify-content: center; flex-wrap: wrap; }
    }

    .tab {
      padding: 7px 18px;
      border-radius: 999px;
      background: #fff;
      border: 2px solid rgba(196, 154, 69, 0.45);
      white-space: nowrap;
      font-size: 0.98rem;
      transition: all 0.15s ease;
    }

    .tab[aria-selected="true"] {
      background: var(--wine);
      color: #fff;
      border-color: var(--wine);
    }

    .stats-bar {
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
      margin: 14px 0 4px;
    }

    .stat-pill {
      background: rgba(255, 255, 255, 0.88);
      border: 1.5px solid rgba(196, 154, 69, 0.48);
      border-radius: 999px;
      padding: 5px 14px;
      font-size: 0.9rem;
      color: var(--ink);
      box-shadow: 0 3px 10px rgba(107, 45, 49, 0.06);
    }

    .stat-pill b { color: var(--wine); font-weight: 400; }

    .toolbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
      padding: 12px 0 16px;
    }

    .toolbar .tabs { padding: 0; flex: 1; justify-content: flex-start; }

    .sort-toggle {
      display: inline-flex;
      background: rgba(255, 255, 255, 0.85);
      border: 1.5px solid rgba(196, 154, 69, 0.5);
      border-radius: 999px;
      padding: 3px;
      gap: 2px;
      flex-shrink: 0;
    }

    .sort-btn {
      padding: 4px 12px;
      border-radius: 999px;
      font-size: 0.86rem;
      color: var(--muted);
      transition: all 0.15s ease;
    }

    .sort-btn[aria-pressed="true"] { background: var(--wine); color: #fff; }

    .new-badge { background: #E05252 !important; color: #fff !important; letter-spacing: 0.04em; }

    .memo-text { padding: 4px 6px 2px; font-size: 0.98rem; color: var(--ink); word-break: break-word; }

    .memo-input {
      width: 100%;
      margin-top: 4px;
      padding: 8px 12px;
      border-radius: 12px;
      border: 1.5px solid rgba(196, 154, 69, 0.65);
      background: rgba(255, 255, 255, 0.9);
      font-size: 0.95rem;
      color: var(--ink);
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(290px, 1fr));
      gap: 18px;
      padding-bottom: 22px;
    }

    .empty {
      grid-column: 1 / -1;
      text-align: center;
      padding: 46px 16px;
      color: var(--muted);
      background: rgba(255, 255, 255, 0.55);
      border-radius: 24px;
      border: 1.5px dashed var(--border);
    }

    .card {
      background: #FFFDF8;
      border-radius: 22px;
      overflow: hidden;
      box-shadow: 0 6px 18px rgba(107, 45, 49, 0.1);
      border: 2px solid #E6D6B8;
      display: flex;
      flex-direction: column;
      padding: 9px;
    }

    .ph {
      position: relative;
      aspect-ratio: 4 / 3;
      background: var(--beige);
      border-radius: 16px;
      overflow: hidden;
      user-select: none;
      -webkit-user-select: none;
      touch-action: manipulation;
    }

    .ph img { width: 100%; height: 100%; object-fit: cover; display: block; -webkit-user-drag: none; }

    .badges {
      position: absolute;
      left: 8px;
      top: 8px;
      display: flex;
      gap: 5px;
      flex-wrap: wrap;
      max-width: calc(100% - 48px);
    }

    .badges b {
      font-weight: 400;
      font-size: 0.8rem;
      padding: 2px 10px;
      border-radius: 999px;
      background: var(--wine);
      color: #fff;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.14);
    }

    .badges b + b { background: rgba(255, 255, 255, 0.95); color: var(--wine); }

    .del {
      position: absolute;
      right: 8px;
      top: 8px;
      width: 32px;
      height: 32px;
      border-radius: 50%;
      background: var(--wine);
      color: #fff;
      font-size: 0.9rem;
      display: grid;
      place-items: center;
      box-shadow: 0 3px 10px rgba(107, 45, 49, 0.3);
      border: 1.5px solid rgba(255, 255, 255, 0.85);
    }

    .rx {
      position: absolute;
      right: 8px;
      bottom: 8px;
      display: flex;
      gap: 5px;
      flex-wrap: wrap;
      justify-content: flex-end;
      max-width: calc(100% - 16px);
      z-index: 2;
    }

    .rx-chip {
      display: inline-flex;
      align-items: center;
      gap: 3px;
      background: rgba(255, 255, 255, 0.94);
      border: 1.5px solid rgba(196, 154, 69, 0.55);
      border-radius: 999px;
      padding: 2px 9px;
      font-size: 0.92rem;
      color: var(--wine);
      box-shadow: 0 2px 8px rgba(45, 42, 38, 0.16);
    }

    .meta {
      padding: 9px 6px 2px;
      font-size: 0.84rem;
      color: var(--muted);
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .cm {
      padding: 4px 6px;
      font-size: 0.94rem;
      max-height: 128px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .cm-row {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 6px;
      background: var(--cream);
      padding: 5px 9px;
      border-radius: 10px;
    }

    .cm-row b { color: var(--wine); font-weight: 400; margin-right: 5px; }
    .cm-del { font-size: 0.78rem; color: var(--muted); padding: 0 4px; flex-shrink: 0; }

    .cin { display: flex; gap: 6px; padding: 7px 2px 2px; margin-top: auto; }
    .cin input {
      flex: 1;
      min-width: 0;
      font-size: 0.92rem;
      padding: 7px 12px;
      border-radius: 12px;
      border: 1.5px solid rgba(196, 154, 69, 0.55);
      background: #fff;
      color: var(--ink);
    }
    .cin button { color: var(--wine); font-size: 1.15rem; padding: 0 9px; border-radius: 10px; background: var(--yellow); }

    /* 소원 섹션 */
    .wish-section { margin: 28px auto 0; padding: 0 18px; max-width: 960px; }
    .wish-card-wrap {
      background: linear-gradient(180deg, #FFFDF8 0%, #FBF2DA 100%);
      border-radius: 26px;
      border: 2px solid #E6D6B8;
      padding: 24px 20px;
      box-shadow: 0 10px 28px rgba(107, 45, 49, 0.08);
    }
    .wish-card-wrap h2 { font-size: 1.35rem; text-align: center; color: var(--wine); margin-bottom: 4px; }
    .wish-sub { text-align: center; font-size: 0.9rem; color: var(--muted); margin-bottom: 16px; }
    .wish-form {
      background: #fff;
      border-radius: 18px;
      border: 2px solid rgba(196, 154, 69, 0.45);
      padding: 14px;
      display: grid;
      grid-template-columns: 1fr 1.6fr auto;
      gap: 10px;
      align-items: center;
    }
    .wish-form input {
      width: 100%;
      padding: 9px 12px;
      border-radius: 12px;
      border: 1.5px solid rgba(196, 154, 69, 0.55);
      background: var(--cream);
      font-size: 0.95rem;
      color: var(--ink);
    }
    .wish-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(210px, 1fr));
      gap: 12px;
      margin-top: 16px;
    }
    .wish-item {
      position: relative;
      background: #fff;
      border-radius: 18px;
      border: 1.5px solid #E8D5B0;
      padding: 14px 15px;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }
    .wish-head { display: flex; align-items: center; gap: 8px; }
    .wish-av { width: 34px; height: 34px; border-radius: 50%; display: grid; place-items: center; font-size: 1.15rem; }
    .wish-name { font-size: 1rem; color: var(--wine); }
    .wish-word {
      display: inline-block;
      align-self: flex-start;
      background: var(--yellow);
      border: 1px solid rgba(196, 154, 69, 0.5);
      border-radius: 999px;
      padding: 2px 11px;
      font-size: 0.9rem;
    }
    .wish-text { font-size: 0.95rem; word-break: break-word; }
    .wish-del {
      position: absolute;
      right: 9px;
      top: 9px;
      width: 24px;
      height: 24px;
      border-radius: 50%;
      background: rgba(107, 45, 49, 0.1);
      color: var(--wine);
      font-size: 0.78rem;
      display: grid;
      place-items: center;
    }

    /* 익명 보드 */
    .board { margin: 26px auto 0; padding: 0 18px 26px; max-width: 960px; }
    .board-card {
      background: linear-gradient(180deg, #FFFDF8 0%, var(--sand) 100%);
      border-radius: 26px;
      border: 2px solid #E6D6B8;
      padding: 24px 20px;
      box-shadow: 0 10px 28px rgba(107, 45, 49, 0.08);
    }
    .board h2 { font-size: 1.35rem; margin-bottom: 14px; text-align: center; color: var(--wine); }
    .bbox {
      background: #fff;
      border-radius: 18px;
      border: 2px solid rgba(196, 154, 69, 0.45);
      padding: 14px 16px;
    }
    .bbox textarea {
      width: 100%;
      border: 0;
      resize: vertical;
      min-height: 72px;
      background: transparent;
      font-size: 1rem;
      color: var(--ink);
    }
    .bbox textarea:focus { outline: none; }
    .bft { display: flex; justify-content: space-between; align-items: center; font-size: 0.88rem; color: var(--muted); margin-top: 8px; }
    .bft .btn { font-size: 0.96rem; padding: 0.5em 1.6em; }
    .notes { display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 12px; margin-top: 18px; }
    .note {
      position: relative;
      background: #FFF9E6;
      padding: 14px 36px 14px 16px;
      border-radius: 16px;
      border: 1.5px solid #EBD7A8;
      word-break: break-word;
    }
    .note:nth-child(even) { background: #FFF2EA; border-color: #EBCFC0; }
    .note button {
      position: absolute;
      right: 8px;
      top: 8px;
      width: 24px;
      height: 24px;
      border-radius: 50%;
      background: rgba(107, 45, 49, 0.1);
      font-size: 0.78rem;
      color: var(--wine);
      display: grid;
      place-items: center;
    }

    /* 하단 2027 가족 생일 & 기념일 달력 */
    .fam-cal-section { margin: 0 auto; padding: 0 18px 86px; max-width: 960px; }
    .fam-cal-card {
      background: linear-gradient(180deg, #FFFDF8 0%, var(--yellow) 100%);
      border-radius: 26px;
      border: 2px solid #E6D6B8;
      padding: 22px 20px;
      box-shadow: 0 10px 28px rgba(107, 45, 49, 0.08);
    }
    .fam-cal-card h2 { font-size: 1.35rem; text-align: center; color: var(--wine); margin-bottom: 4px; }
    .fam-cal-sub { text-align: center; font-size: 0.9rem; color: var(--muted); margin-bottom: 14px; }
    .fam-cal-shell {
      background: #FFFDF8;
      border: 1.5px solid var(--border);
      border-radius: 20px;
      overflow: hidden;
    }
    .fam-cal-head {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 8px 12px;
      background: var(--beige);
      border-bottom: 1.5px solid var(--border);
    }
    .fam-cal-head button {
      width: 32px;
      height: 32px;
      border-radius: 50%;
      background: #fff;
      border: 1px solid rgba(196, 154, 69, 0.55);
      color: var(--wine);
      font-size: 1.3rem;
      display: grid;
      place-items: center;
    }
    .fam-cal-month { font-size: 1.15rem; color: var(--wine); letter-spacing: 0.02em; }
    .fam-cal-grid {
      display: grid;
      grid-template-columns: repeat(7, minmax(0, 1fr));
      grid-auto-rows: minmax(58px, auto);
      text-align: center;
    }
    .fam-cal-dow {
      font-size: 0.84rem;
      color: var(--wine);
      background: rgba(241, 230, 211, 0.55);
      padding: 6px 2px;
      border-right: 1px solid rgba(226, 210, 184, 0.65);
      border-bottom: 1px solid rgba(226, 210, 184, 0.8);
    }
    .fam-cal-dow:last-child { border-right: 0; }
    .fam-cal-cell {
      height: 100%;
      min-height: 58px;
      background: #fff;
      border-right: 1px solid rgba(226, 210, 184, 0.55);
      border-bottom: 1px solid rgba(226, 210, 184, 0.55);
      padding: 5px;
      display: flex;
      flex-direction: column;
      align-items: flex-start;
      gap: 3px;
    }
    .fam-cal-cell:nth-child(7n) { border-right: 0; }
    .fam-cal-cell.empty { background: #F5EFE6; }
    .fam-cal-cell.has-anni { background: #FFF7E2; box-shadow: inset 0 0 0 2px var(--gold); }
    .fam-cal-num { font-size: 0.86rem; color: var(--ink); line-height: 1; }
      background: var(--wine);
      color: #fff;
      font-size: 0.72rem;
      padding: 2px 6px;
      border-radius: 999px;
      text-align: center;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }
    .fam-cal-dday { font-size: 0.7rem; color: var(--wine); align-self: center; line-height: 1.1; }
    .fam-cal-legend { display: flex; flex-wrap: wrap; justify-content: center; gap: 8px; margin-top: 14px; }
    .fam-cal-pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: #fff;
      border: 1.5px solid rgba(196, 154, 69, 0.5);
      border-radius: 999px;
      padding: 5px 12px;
      font-size: 0.86rem;
    }
    .fam-cal-pill b { color: var(--wine); font-weight: 400; }

    /* 오버레이 & 모달 */
    .ov {
      position: fixed;
      inset: 0;
      display: none;
      place-items: center;
      padding: 14px;
      z-index: 60;
      background: rgba(45, 42, 38, 0.36);
    }
    .ov.on { display: grid; }
    #rxov { -webkit-backdrop-filter: blur(10px); backdrop-filter: blur(10px); background: rgba(45, 42, 38, 0.25); }
    .rxbox { background: #fff; border-radius: 24px; padding: 16px 18px; box-shadow: 0 14px 44px rgba(0, 0, 0, 0.28); }
    .rxrow { display: flex; justify-content: center; gap: 4px; margin-bottom: 4px; }
    .rxrow:last-child { margin-bottom: 0; }
    .rxbox button { font-size: 2rem; padding: 6px; border-radius: 14px; }
    .rxbox button:hover, .rxbox button.me { background: var(--yellow); transform: scale(1.1); }

    .detail-box {
      background: var(--cream);
      border: 2px solid var(--border);
      border-radius: 24px;
      padding: 22px;
      width: min(360px, 100%);
      text-align: center;
    }
    .detail-list { display: flex; flex-direction: column; gap: 8px; max-height: 240px; overflow-y: auto; margin: 14px 0 18px; text-align: left; }
    .detail-row { display: flex; justify-content: space-between; align-items: center; background: #fff; border: 1px solid var(--border); border-radius: 14px; padding: 9px 13px; }
    .detail-del { color: var(--wine); font-size: 0.85rem; padding: 3px 9px; border-radius: 999px; background: #FCEAE9; }

    #lbov { -webkit-backdrop-filter: blur(8px); backdrop-filter: blur(8px); background: rgba(28, 22, 18, 0.78); z-index: 75; }
    .lb-box {
      position: relative;
      max-width: min(860px, 95vw);
      max-height: 92vh;
      background: var(--cream);
      border-radius: 24px;
      padding: 14px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    .lb-box img { max-width: 100%; max-height: 70vh; object-fit: contain; border-radius: 16px; background: var(--beige); }
    .lb-meta { display: flex; justify-content: space-between; gap: 8px; flex-wrap: wrap; font-size: 0.92rem; color: var(--muted); }
    .lb-meta b { color: var(--wine); font-weight: 400; }
    .lb-memo { font-size: 1.08rem; }
    .lb-close {
      position: absolute;
      right: 12px;
      top: 12px;
      width: 34px;
      height: 34px;
      border-radius: 50%;
      background: rgba(45, 42, 38, 0.75);
      color: #fff;
      font-size: 1.1rem;
      display: grid;
      place-items: center;
    }

    .up {
      background: var(--yellow);
      border-radius: 24px;
      padding: 22px;
      width: min(740px, 100%);
      max-height: 94vh;
      overflow-y: auto;
      border: 2px solid rgba(196, 154, 69, 0.65);
      position: relative;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 20px;
    }
    .upl { position: relative; align-self: start; }
    .prev { width: 100%; max-height: 360px; object-fit: cover; border-radius: 22px; display: block; aspect-ratio: 1; border: 3px solid #fff; }
    .upl .badge { position: absolute; left: 10px; top: 10px; background: var(--wine); color: #fff; font-size: 0.82rem; padding: 3px 11px; border-radius: 999px; }
    .up h3 { font-size: 1rem; margin: 0 0 8px; }
    .up h3:not(:first-child) { margin-top: 15px; }
    .upx { position: absolute; right: 14px; top: 10px; font-size: 1.25rem; color: var(--muted); }
    .chips { display: flex; gap: 6px; flex-wrap: wrap; }
    .chip { padding: 5px 13px; border-radius: 999px; border: 1.5px solid rgba(196, 154, 69, 0.7); background: rgba(255, 255, 255, 0.72); font-size: 0.9rem; }
    .chip[aria-pressed="true"] { background: var(--wine); color: #fff; border-color: var(--wine); }

    .calh { display: flex; justify-content: space-between; align-items: center; gap: 6px; margin-bottom: 10px; }
    .cal-title { font-size: 1.15rem; color: var(--wine); }
    .calh button { font-size: 1.4rem; width: 34px; height: 34px; border-radius: 50%; display: grid; place-items: center; color: var(--wine); background: rgba(255, 255, 255, 0.55); }
    .cal-viewport { overflow: hidden; padding: 2px; }
    .days { display: grid; grid-template-columns: repeat(7, 1fr); text-align: center; gap: 4px; font-size: 0.94rem; }
    .days.slide-next { animation: calNext 0.34s cubic-bezier(0.22, 1, 0.36, 1); }
    .days.slide-prev { animation: calPrev 0.34s cubic-bezier(0.22, 1, 0.36, 1); }
    @keyframes calNext { from { opacity: 0; transform: translateX(36px); } to { opacity: 1; transform: translateX(0); } }
    @keyframes calPrev { from { opacity: 0; transform: translateX(-36px); } to { opacity: 1; transform: translateX(0); } }
    .days i { font-style: normal; font-size: 0.76rem; color: var(--muted); }
    .d { aspect-ratio: 1; position: relative; display: grid; place-items: center; border-radius: 50%; z-index: 0; }
    .d.sel { color: var(--wine); }
    .d.sel::before { content: ""; position: absolute; inset: 2px; background: #fff; border-radius: 50%; z-index: -1; }
    .upok { width: 100%; margin-top: 16px; }

    .fab-up {
      position: fixed;
      right: 22px;
      bottom: 22px;
      z-index: 40;
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: var(--wine);
      color: #fff;
      padding: 13px 22px;
      border-radius: 999px;
      font-size: 1.05rem;
      box-shadow: 0 8px 24px rgba(107, 45, 49, 0.34);
    }

    .cf { background: #fff; border-radius: 22px; padding: 22px 24px; text-align: center; max-width: 340px; width: 100%; }
    .cf p { margin-bottom: 16px; font-size: 1.04rem; }
    .cf .btn + .btn { margin-left: 8px; }

    #toast {
      position: fixed;
      left: 50%;
      bottom: 24px;
      transform: translateX(-50%);
      background: var(--ink);
      color: #fff;
      padding: 12px 18px;
      border-radius: 14px;
      z-index: 200;
      max-width: 90vw;
      white-space: pre-line;
      display: none;
      font-size: 0.96rem;
    }

    #conf { position: fixed; inset: 0; pointer-events: none; z-index: 99; }

    @media (max-width: 820px) {
      .top { grid-template-columns: 1fr; justify-items: center; text-align: center; }
      .top-title, .top-actions { justify-self: center; }
    }

    @media (max-width: 660px) {
      .up { grid-template-columns: 1fr; }
      .prev { aspect-ratio: 4 / 3; }
      .members { grid-template-columns: repeat(2, 1fr); }
      .rxbox button { font-size: 1.6rem; }
      .wish-form { grid-template-columns: 1fr; }
      .fam-cal-grid { grid-auto-rows: minmax(50px, auto); }
      .fam-cal-cell { min-height: 50px; padding: 4px; }
    }
  </style>
</head>
<body>
  <!-- 단일 숨김 파일 입력 -->
  <input id="file" type="file" accept="image/*" style="position:fixed;left:-9999px;top:0;opacity:0" tabindex="-1" />

  <!-- 멤버 선택 -->
  <section id="who" class="screen">
    <span class="sp" style="left:8%;top:12%;font-size:2rem">✦</span>
    <span class="sp" style="right:10%;top:18%;font-size:1.4rem">✦</span>
    <div>
      <h1>당신은 가족구성원중 누구입니까?</h1>
      <div class="members" id="mem"></div>
      <div class="agebox">
        나이 설정
        <input id="age" type="number" min="1" max="120" value="13" aria-label="나이" />
        세
      </div>
      <button class="btn" id="whoOk" type="button" disabled>선택 완료 →</button>
    </div>
  </section>

  <!-- 첫 방문 인트로 -->
  <section id="intro" class="screen">
    <span class="sp" style="left:12%;top:16%;font-size:2.2rem">✦</span>
    <span class="sp" style="right:14%;bottom:22%;font-size:1.6rem">✦</span>
    <span class="sp" style="right:22%;top:12%;font-size:1.1rem">✦</span>
    <p class="tx" id="t1">이곳은 우리 가족의<br />2026년을 기억할 수 있는 곳입니다.</p>
    <p class="tx" id="t2">2026년을 기억하기 위한<br />올해의 추억에 남을만한 사진을 업로드 해주세요.</p>
    <button class="pill" id="introUp" type="button">📷 업로드 ▸</button>
    <button id="skip" type="button">건너뛰기 ›</button>
  </section>

  <!-- 메인 앨범 -->
  <section id="main" class="screen">
    <div class="wrap">
      <div class="top">
        <div class="top-title"><h1>우리 가족의 2026 앨범</h1></div>
        <div class="cdline" id="cd"></div>
        <div class="top-actions">
          <span class="user-chip" id="userChip"></span>
          <button class="mini" id="replay" type="button">인트로 다시 보기</button>
          <button class="mini" id="chg" type="button">프로필 변경</button>
        </div>
      </div>

      <div class="bn" id="bn" style="display:none"></div>
      <div class="stats-bar" id="statsBar"></div>

      <div class="toolbar">
        <div class="tabs" id="tabs" role="tablist"></div>
        <div class="sort-toggle">
          <button class="sort-btn" id="sortLatest" type="button" aria-pressed="true">최신순</button>
          <button class="sort-btn" id="sortDate" type="button" aria-pressed="false">날짜순</button>
        </div>
      </div>

      <div class="grid" id="grid"></div>
    </div>

    <!-- 소원 -->
    <section class="wish-section">
      <div class="wish-card-wrap">
        <h2>✨ 나의 2026년 한 단어 &amp; 2027년 소원</h2>
        <p class="wish-sub">이름과 아바타가 보이는 우리 가족의 연말 다짐 카드예요</p>
        <form class="wish-form" id="wishForm">
          <input id="wishWord" type="text" maxlength="20" placeholder="2026년 한 단어 (예: 감사)" required />
          <input id="wishText" type="text" maxlength="100" placeholder="2027년에 꼭 하고 싶은 소원" required />
          <button class="btn" type="submit">등록</button>
        </form>
        <div class="wish-grid" id="wishGrid"></div>
      </div>
    </section>

    <!-- 익명 메시지 보드 -->
    <section class="board">
      <div class="board-card">
        <h2>💌 우리 가족 익명 메시지 보드</h2>
        <div class="bbox">
          <textarea id="noteInput" maxlength="200" placeholder="가족들에게 전하고 싶은 따뜻한 한마디를 익명으로 남겨보세요. (200자 이내)"></textarea>
          <div class="bft">
            <span id="noteCount">0 / 200</span>
            <button class="btn" id="noteBtn" type="button">남기기</button>
          </div>
        </div>
        <div class="notes" id="notes"></div>
      </div>
    </section>

    <!-- 하단 가족 생일 & 결혼기념일 달력 (2027 기준) -->
    <section class="fam-cal-section" aria-label="가족 생일 및 기념일 달력">
      <div class="fam-cal-card">
        <h2>🗓️ 우리 가족 생일 &amp; 기념일 달력 (2027 기준)</h2>
        <p class="fam-cal-sub">주영 생신(9/4) · 세훈 생일(9/17) · 정선 생신(11/2) · 서연 생일(3/6) · 결혼기념일(6/1, 2008년~)</p>
        <div class="fam-cal-shell">
          <div class="fam-cal-head">
            <button id="famCalPrev" type="button" aria-label="이전 달">‹</button>
            <span class="fam-cal-month" id="famCalMonth">2027년 12월</span>
            <button id="famCalNext" type="button" aria-label="다음 달">›</button>
          </div>
          <div class="fam-cal-grid" id="famCalGrid"></div>
        </div>
        <div class="fam-cal-legend" id="famCalLegend"></div>
      </div>
    </section>

    <button class="fab-up" id="fabUp" type="button">📷 사진 올리기</button>
  </section>

  <!-- 업로드 모달 -->
  <div class="ov" id="upov">
    <div class="up">
      <button class="upx" id="upx" type="button" aria-label="닫기">✕</button>
      <div class="upl">
        <img id="prev" class="prev" alt="미리보기" />
        <span class="badge" id="upBadge">여행</span>
      </div>
      <div>
        <h3>카테고리 선택</h3>
        <div class="chips" id="upChips"></div>

        <h3>2026년 날짜 선택</h3>
        <div class="calh">
          <button id="calPrev" type="button" aria-label="이전 달">‹</button>
          <span class="cal-title" id="calTitle">2026년 12월</span>
          <button id="calNext" type="button" aria-label="다음 달">›</button>
        </div>
        <div class="cal-viewport">
          <div class="days" id="calDays"></div>
        </div>

        <h3>한 줄 메모 (선택)</h3>
        <input id="upMemo" class="memo-input" type="text" maxlength="80" placeholder="예: 강릉 바다에서 바람 맞은 날" />

        <button class="btn upok" id="upOk" type="button" disabled>추억 저장하기 🎉</button>
      </div>
    </div>
  </div>

  <!-- 감정표현 오버레이 -->
  <div class="ov" id="rxov"><div class="rxbox" id="rxbox"></div></div>

  <!-- 감정표현 상세 모달 -->
  <div class="ov" id="rxDetOv">
    <div class="detail-box">
      <h3 id="rxDetTitle" style="font-size:1.35rem;color:var(--wine)">반응 상세</h3>
      <div class="detail-list" id="rxDetList"></div>
      <button class="btn ghost" id="rxDetClose" type="button">닫기</button>
    </div>
  </div>

  <!-- 라이트박스 -->
  <div class="ov" id="lbov">
    <div class="lb-box">
      <button class="lb-close" id="lbClose" type="button" aria-label="닫기">✕</button>
      <img id="lbImg" alt="크게 보기" />
      <div class="lb-meta" id="lbMeta"></div>
      <div class="lb-memo" id="lbMemo"></div>
    </div>
  </div>

  <!-- 확인 모달 -->
  <div class="ov" id="cfov">
    <div class="cf">
      <p id="cfMsg"></p>
      <button class="btn" id="cfYes" type="button">확인</button>
      <button class="btn ghost" id="cfNo" type="button">취소</button>
    </div>
  </div>

  <div id="toast"></div>
  <canvas id="conf"></canvas>

  <script type="module">
    import { initializeApp } from 'https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js';
    import { getAuth, signInAnonymously, signInWithCustomToken } from 'https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js';
    import {
      getFirestore,
      doc,
      getDoc,
      setDoc,
      onSnapshot
    } from 'https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js';

    const appId = typeof __app_id !== 'undefined' ? __app_id : 'family-2026-album';
    const rawConfig = typeof __firebase_config !== 'undefined' ? __firebase_config : '';
    let cloudDb = null;
    let cloudDocRef = null;
    let cloudUser = null;
    let cloudReady = false;
    let cloudUnsubscribe = null;
    let isApplyingCloudState = false;

    function getSharedDocRef(db) {
      return doc(db, 'artifacts', appId, 'public', 'data', 'family_album_2026', 'main');
    }

    async function initCloudSync() {
      if (!rawConfig) return;
      try {
        const firebaseConfig = typeof rawConfig === 'string' ? JSON.parse(rawConfig) : rawConfig;
        const app = initializeApp(firebaseConfig);
        const auth = getAuth(app);
        cloudDb = getFirestore(app);

        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
        cloudUser = auth.currentUser;
        if (!cloudUser) return;

        cloudDocRef = getSharedDocRef(cloudDb);
        cloudReady = true;

        const snap = await getDoc(cloudDocRef);
        if (snap.exists()) {
          applyCloudSnapshot(snap.data());
        } else if (
          state.photos.length ||
          state.wishes.length ||
          state.notes.length
        ) {
          await pushCloudState();
        }

        cloudUnsubscribe = onSnapshot(
          cloudDocRef,
          (docSnap) => {
            if (!docSnap.exists()) return;
            applyCloudSnapshot(docSnap.data());
          },
          () => {
            toast('공용 저장소 연결을 확인해 주세요.');
          }
        );
      } catch {
        cloudReady = false;
      }
    }

    function applyCloudSnapshot(data) {
      if (!data) return;
      isApplyingCloudState = true;
      state = {
        photos: Array.isArray(data.photos) ? data.photos : [],
        wishes: Array.isArray(data.wishes) ? data.wishes : [],
        notes: Array.isArray(data.notes) ? data.notes : []
      };
      memoryStore = state;
      try { localStorage.setItem(KEY, JSON.stringify(state)); } catch {}
      if (document.getElementById('main').classList.contains('on')) {
        renderAll();
      }
      isApplyingCloudState = false;
    }

    async function pushCloudState() {
      if (!cloudReady || !cloudDocRef || !cloudUser || isApplyingCloudState) return;
      try {
        await setDoc(
          cloudDocRef,
          {
            photos: state.photos,
            wishes: state.wishes,
            notes: state.notes,
            updatedBy: me ? me.id : cloudUser.uid,
            updatedAt: Date.now()
          },
          { merge: true }
        );
      } catch {
        toast('공용 저장소 저장에 실패했어요. 사진 용량을 줄여 다시 시도해 보세요.');
      }
    }

    window.__FAMILY_CLOUD__ = {
      init: initCloudSync,
      push: pushCloudState
    };
  </script>
  <script>
    const MEMBERS = [
      { id: '정선', label: '정선', role: '엄마', emoji: '🌷', bg: '#FCE4EC', defaultAge: 47 },
      { id: '주영', label: '주영', role: '아빠', emoji: '🧭', bg: '#E3F2FD', defaultAge: 45 },
      { id: '서연', label: '서연', role: '누나', emoji: '✨', bg: '#F3E5F5', defaultAge: 17 },
      { id: '세훈', label: '세훈', role: '나', emoji: '✈️', bg: '#FFF3E0', defaultAge: 13 }
    ];

    const ANNIVERSARIES = [
      { month: 3, day: 6, label: '서연 생일', icon: '🎂' },
      { month: 6, day: 1, label: '결혼기념일', icon: '💍', since: 2008 },
      { month: 9, day: 4, label: '주영 생신', icon: '🎈' },
      { month: 9, day: 17, label: '세훈 생일', icon: '🎁' },
      { month: 11, day: 2, label: '정선 생신', icon: '💐' }
    ];

    const CATS = ['전체', '여행', '웃겼던 일', '기억에 남는 일', '음식'];
    const UP_CATS = ['여행', '웃겼던 일', '기억에 남는 일', '음식'];
    const EMOJIS_ROW1 = ['😀', '🤣', '😍', '🥳', '😡', '😱'];
    const EMOJIS_ROW2 = ['😏', '😞', '🤭', '🤗', '🤔'];
    const EMOJIS_ROW3 = ['🫣', '🤢', '🤤', '😯', '❤️'];

    const KEY = 'family_2026_album_state_v1';
    const ME_KEY = 'family_2026_album_me_v1';

    let memoryStore = { photos: [], wishes: [], notes: [] };
    let state = loadState();
    let me = loadMe();
    let selectedMemberId = me ? me.id : null;
    let currentCat = '전체';
    let currentSort = 'latest';
    let introTimers = [];

    let pendingImg = null;
    let pendingCat = '여행';
    let calMonth = 11;
    let calDir = 0;
    let pickedDate = '2026-12-20';
    let cfCallback = null;

    const FAM_CAL_YEAR = 2027;
    let famCalMonth = new Date().getFullYear() === FAM_CAL_YEAR ? new Date().getMonth() : 11;

    function loadState() {
      try {
        const raw = JSON.parse(localStorage.getItem(KEY) || '{}');
        const parsed = {
          photos: Array.isArray(raw.photos) ? raw.photos : [],
          wishes: Array.isArray(raw.wishes) ? raw.wishes : [],
          notes: Array.isArray(raw.notes) ? raw.notes : []
        };
        memoryStore = parsed;
        return parsed;
      } catch {
        return memoryStore;
      }
    }

    function saveState() {
      memoryStore = state;
      try {
        localStorage.setItem(KEY, JSON.stringify(state));
      } catch {
        toast('저장소 용량이 가득 차서 이번 세션 메모리에만 보관 중이에요.');
      }
      if (window.__FAMILY_CLOUD__) {
        window.__FAMILY_CLOUD__.push();
      }
    }

    function loadMe() {
      try { return JSON.parse(localStorage.getItem(ME_KEY) || 'null'); }
      catch { return null; }
    }

    function show(id) {
      document.querySelectorAll('.screen').forEach((s) => s.classList.toggle('on', s.id === id));
    }

    function toast(msg) {
      const el = document.getElementById('toast');
      el.textContent = msg;
      el.style.display = 'block';
      clearTimeout(toast._t);
      toast._t = setTimeout(() => { el.style.display = 'none'; }, 2400);
    }

    function confirmModal(msg, onYes) {
      document.getElementById('cfMsg').textContent = msg;
      cfCallback = onYes;
      document.getElementById('cfov').classList.add('on');
    }

    document.getElementById('cfYes').onclick = () => {
      document.getElementById('cfov').classList.remove('on');
      if (cfCallback) cfCallback();
      cfCallback = null;
    };
    document.getElementById('cfNo').onclick = () => {
      document.getElementById('cfov').classList.remove('on');
      cfCallback = null;
    };

    /* 1. 멤버 선택 */
    function renderMembers() {
      const box = document.getElementById('mem');
      box.innerHTML = '';
      MEMBERS.forEach((m) => {
        const b = document.createElement('button');
        b.type = 'button';
        b.className = 'mem';
        b.setAttribute('aria-pressed', String(selectedMemberId === m.id));
        b.innerHTML = `
          <div class="av" style="background:${m.bg}">${m.emoji}</div>
          <div>${m.label}</div>
          <div style="font-size:0.8rem;color:var(--muted)">${m.role}</div>
        `;
        b.onclick = () => {
          selectedMemberId = m.id;
          document.getElementById('age').value = m.defaultAge;
          document.getElementById('whoOk').disabled = false;
          renderMembers();
        };
        box.appendChild(b);
      });
      document.getElementById('whoOk').disabled = !selectedMemberId;
    }

    document.getElementById('whoOk').onclick = () => {
      const m = MEMBERS.find((x) => x.id === selectedMemberId);
      if (!m) return;
      const age = Math.max(1, Math.min(120, Number(document.getElementById('age').value) || m.defaultAge));
      me = { ...m, age };
      try { localStorage.setItem(ME_KEY, JSON.stringify(me)); } catch {}
      playIntro();
    };

    /* 2. 인트로 */
    function clearIntroTimers() { introTimers.forEach(clearTimeout); introTimers = []; }

    function playIntro() {
      clearIntroTimers();
      show('intro');
      const t1 = document.getElementById('t1');
      const t2 = document.getElementById('t2');
      const up = document.getElementById('introUp');
      [t1, t2, up].forEach((el) => { el.className = el.id === 'introUp' ? 'pill' : 'tx'; });
      introTimers.push(setTimeout(() => t1.classList.add('show'), 200));
      introTimers.push(setTimeout(() => { t1.classList.remove('show'); t1.classList.add('hide'); }, 2600));
      introTimers.push(setTimeout(() => t2.classList.add('show'), 3300));
      introTimers.push(setTimeout(() => { t2.classList.remove('show'); t2.classList.add('hide'); }, 6100));
      introTimers.push(setTimeout(() => up.classList.add('show'), 6750));
      introTimers.push(setTimeout(() => enterMain(), 9200));
    }

    function enterMain() {
      clearIntroTimers();
      show('main');
      renderAll();
    }

    document.getElementById('skip').onclick = enterMain;
    document.getElementById('replay').onclick = playIntro;
    document.getElementById('chg').onclick = () => { renderMembers(); show('who'); };

    /* 3. 카운트다운 */
    function updateCountdown() {
      const now = new Date();
      const target = new Date('2027-01-01T00:00:00+09:00');
      const cd = document.getElementById('cd');
      const bn = document.getElementById('bn');
      const diff = target - now;
      if (diff <= 0) {
        cd.innerHTML = '🎉 <b>2027</b> 새해가 밝았어요!';
        bn.style.display = 'block';
        bn.textContent = '2026년의 소중한 추억을 영원히 간직해요 ✨';
        return;
      }
      const d = Math.floor(diff / 86400000);
      const h = Math.floor((diff % 86400000) / 3600000);
      const m = Math.floor((diff % 3600000) / 60000);
      const s = Math.floor((diff % 60000) / 1000);
      cd.innerHTML = `2026년까지 <b>D-${d}</b> · <b>${String(h).padStart(2, '0')}:${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}</b>`;
    }
    setInterval(updateCountdown, 1000);
    updateCountdown();

    /* 4. 탭 & 정렬 & 통계 */
    function renderTabs() {
      const box = document.getElementById('tabs');
      box.innerHTML = '';
      CATS.forEach((c) => {
        const b = document.createElement('button');
        b.type = 'button';
        b.className = 'tab';
        b.textContent = c;
        b.setAttribute('aria-selected', String(currentCat === c));
        b.onclick = () => { currentCat = c; renderTabs(); renderGrid(); };
        box.appendChild(b);
      });
    }

    document.getElementById('sortLatest').onclick = () => {
      currentSort = 'latest';
      document.getElementById('sortLatest').setAttribute('aria-pressed', 'true');
      document.getElementById('sortDate').setAttribute('aria-pressed', 'false');
      renderGrid();
    };
    document.getElementById('sortDate').onclick = () => {
      currentSort = 'date';
      document.getElementById('sortLatest').setAttribute('aria-pressed', 'false');
      document.getElementById('sortDate').setAttribute('aria-pressed', 'true');
      renderGrid();
    };

    function renderStats() {
      const total = state.photos.length;
      const counts = {};
      let rxCount = 0;
      state.photos.forEach((p) => {
        counts[p.authorId] = (counts[p.authorId] || 0) + 1;
        rxCount += (p.reactions || []).length;
      });
      const topEntry = Object.entries(counts).sort((a, b) => b[1] - a[1])[0];
      const topLabel = topEntry ? `${topEntry[0]} (${topEntry[1]}장)` : '-';
      document.getElementById('statsBar').innerHTML = `
        <span class="stat-pill">📸 총 <b>${total}</b>장</span>
        <span class="stat-pill">👑 최다 업로더: <b>${topLabel}</b></span>
        <span class="stat-pill">❤️ 총 반응 <b>${rxCount}</b>개</span>
      `;
    }

    /* 5. 사진 그리드 */
    function renderGrid() {
      const grid = document.getElementById('grid');
      let list = state.photos.filter((p) => currentCat === '전체' || p.category === currentCat);
      list = list.slice().sort((a, b) => currentSort === 'date' ? a.date.localeCompare(b.date) : b.createdAt - a.createdAt);

      if (!list.length) {
        grid.innerHTML = `<div class="empty">아직 올라온 추억이 없어요.<br />오른쪽 아래 <b>사진 올리기</b> 버튼으로 첫 사진을 남겨보세요!</div>`;
        return;
      }

      grid.innerHTML = '';
      list.forEach((p) => {
        const card = document.createElement('article');
        card.className = 'card';
        const isNew = Date.now() - p.createdAt < 86400000;
        const grouped = {};
        (p.reactions || []).forEach((r) => { grouped[r.emoji] = grouped[r.emoji] || []; grouped[r.emoji].push(r); });
        const rxHtml = Object.entries(grouped).map(([emoji, arr]) => `<button type="button" class="rx-chip" data-emoji="${emoji}">${emoji} ${arr.length}</button>`).join('');
        const commentsHtml = (p.comments || []).map((c) => `
          <div class="cm-row">
            <div><b>${c.authorId}</b>${escapeHtml(c.text)}</div>
            ${me && c.authorId === me.id ? `<button type="button" class="cm-del" data-cid="${c.id}">✕</button>` : ''}
          </div>
        `).join('');

        card.innerHTML = `
          <div class="ph">
            <img src="${p.src}" alt="${escapeHtml(p.memo || p.category)}" />
            <div class="badges">
              <b>${p.category}</b>
              <b>${p.date}</b>
              ${isNew ? '<b class="new-badge">NEW</b>' : ''}
            </div>
            ${me && p.authorId === me.id ? '<button type="button" class="del" title="삭제">✕</button>' : ''}
            <div class="rx">${rxHtml}</div>
          </div>
          <div class="meta"><span>${p.authorEmoji || '📷'} ${p.authorId}</span><span>더블 탭으로 반응 남기기</span></div>
          ${p.memo ? `<div class="memo-text">${escapeHtml(p.memo)}</div>` : ''}
          <div class="cm">${commentsHtml}</div>
          <form class="cin">
            <input type="text" maxlength="100" placeholder="댓글을 남겨보세요..." required />
            <button type="submit" aria-label="댓글 등록">➤</button>
          </form>
        `;

        const ph = card.querySelector('.ph');
        let lastTap = 0;
        let singleTimer = null;
        ph.addEventListener('click', (e) => {
          if (e.target.closest('.del')) return;
          const chip = e.target.closest('.rx-chip');
          if (chip) { openRxDetail(p, chip.dataset.emoji); return; }
          const now = Date.now();
          if (now - lastTap < 320) { clearTimeout(singleTimer); openRxPicker(p.id); }
          else { singleTimer = setTimeout(() => openLightbox(p), 330); }
          lastTap = now;
        });

        const delBtn = card.querySelector('.del');
        if (delBtn) {
          delBtn.onclick = (e) => {
            e.stopPropagation();
            confirmModal('이 추억 사진을 삭제할까요?', () => {
              state.photos = state.photos.filter((x) => x.id !== p.id);
              saveState();
              renderAll();
              toast('사진을 삭제했어요.');
            });
          };
        }

        card.querySelectorAll('.cm-del').forEach((btn) => {
          btn.onclick = () => {
            p.comments = (p.comments || []).filter((c) => c.id !== btn.dataset.cid);
            saveState();
            renderGrid();
          };
        });

        card.querySelector('.cin').onsubmit = (e) => {
          e.preventDefault();
          if (!me) return toast('먼저 프로필을 선택해 주세요.');
          const input = e.target.querySelector('input');
          const txt = input.value.trim();
          if (!txt) return;
          p.comments = p.comments || [];
          p.comments.push({ id: uid(), authorId: me.id, text: txt, createdAt: Date.now() });
          saveState();
          renderGrid();
        };

        grid.appendChild(card);
      });
    }

    function openLightbox(p) {
      document.getElementById('lbImg').src = p.src;
      document.getElementById('lbMeta').innerHTML = `<span><b>${p.category}</b> · ${p.date}</span><span>올린 사람: <b>${p.authorId}</b></span>`;
      document.getElementById('lbMemo').textContent = p.memo || '';
      document.getElementById('lbov').classList.add('on');
    }
    document.getElementById('lbClose').onclick = () => document.getElementById('lbov').classList.remove('on');
    document.getElementById('lbov').onclick = (e) => { if (e.target.id === 'lbov') e.target.classList.remove('on'); };

    function openRxPicker(photoId) {
      const photo = state.photos.find((x) => x.id === photoId);
      const box = document.getElementById('rxbox');
      const renderRow = (arr) => `<div class="rxrow">${arr.map((em) => {
        const isMe = photo && me && (photo.reactions || []).some((r) => r.emoji === em && r.authorId === me.id);
        return `<button type="button" class="${isMe ? 'me' : ''}" data-em="${em}">${em}</button>`;
      }).join('')}</div>`;
      box.innerHTML = renderRow(EMOJIS_ROW1) + renderRow(EMOJIS_ROW2) + renderRow(EMOJIS_ROW3);
      box.querySelectorAll('button').forEach((b) => {
        b.onclick = () => {
          if (!me) return toast('먼저 프로필을 선택해 주세요.');
          if (!photo) return;
          photo.reactions = photo.reactions || [];
          const idx = photo.reactions.findIndex((r) => r.emoji === b.dataset.em && r.authorId === me.id);
          if (idx >= 0) photo.reactions.splice(idx, 1);
          else photo.reactions.push({ id: uid(), emoji: b.dataset.em, authorId: me.id });
          saveState();
          document.getElementById('rxov').classList.remove('on');
          renderAll();
        };
      });
      document.getElementById('rxov').classList.add('on');
    }
    document.getElementById('rxov').onclick = (e) => { if (e.target.id === 'rxov') e.target.classList.remove('on'); };

    function openRxDetail(photo, emoji) {
      document.getElementById('rxDetTitle').textContent = `${emoji} 반응을 남긴 가족`;
      const list = document.getElementById('rxDetList');
      const items = (photo.reactions || []).filter((r) => r.emoji === emoji);
      list.innerHTML = '';
      items.forEach((r) => {
        const row = document.createElement('div');
        row.className = 'detail-row';
        row.innerHTML = `<span>${r.authorId}</span>${me && r.authorId === me.id ? '<button type="button" class="detail-del">삭제</button>' : ''}`;
        const del = row.querySelector('.detail-del');
        if (del) {
          del.onclick = () => {
            photo.reactions = photo.reactions.filter((x) => x.id !== r.id);
            saveState();
            document.getElementById('rxDetOv').classList.remove('on');
            renderAll();
          };
        }
        list.appendChild(row);
      });
      document.getElementById('rxDetOv').classList.add('on');
    }
    document.getElementById('rxDetClose').onclick = () => document.getElementById('rxDetOv').classList.remove('on');
    document.getElementById('rxDetOv').onclick = (e) => { if (e.target.id === 'rxDetOv') e.target.classList.remove('on'); };

    /* 6. 소원 */
    function renderWishes() {
      const grid = document.getElementById('wishGrid');
      grid.innerHTML = '';
      if (!state.wishes.length) {
        grid.innerHTML = `<div style="grid-column:1/-1;text-align:center;color:var(--muted);padding:12px">첫 번째 소원 카드를 남겨보세요 ✨</div>`;
        return;
      }
      state.wishes.forEach((w) => {
        const m = MEMBERS.find((x) => x.id === w.authorId) || { emoji: '✨', bg: '#F1E6D3' };
        const div = document.createElement('div');
        div.className = 'wish-item';
        div.innerHTML = `
          <div class="wish-head"><div class="wish-av" style="background:${m.bg}">${m.emoji}</div><span class="wish-name">${w.authorId}</span></div>
          <span class="wish-word">#${escapeHtml(w.word)}</span>
          <div class="wish-text">${escapeHtml(w.wish)}</div>
          ${me && w.authorId === me.id ? '<button type="button" class="wish-del" title="삭제">✕</button>' : ''}
        `;
        const del = div.querySelector('.wish-del');
        if (del) del.onclick = () => { state.wishes = state.wishes.filter((x) => x.id !== w.id); saveState(); renderWishes(); };
        grid.appendChild(div);
      });
    }

    document.getElementById('wishForm').onsubmit = (e) => {
      e.preventDefault();
      if (!me) return toast('먼저 프로필을 선택해 주세요.');
      const word = document.getElementById('wishWord').value.trim();
      const wish = document.getElementById('wishText').value.trim();
      if (!word || !wish) return;
      state.wishes.unshift({ id: uid(), authorId: me.id, word, wish, createdAt: Date.now() });
      e.target.reset();
      saveState();
      renderWishes();
      toast('소원 카드를 등록했어요!');
    };

    /* 7. 익명 보드 */
    const noteInput = document.getElementById('noteInput');
    noteInput.oninput = () => { document.getElementById('noteCount').textContent = `${noteInput.value.length} / 200`; };
    document.getElementById('noteBtn').onclick = () => {
      if (!me) return toast('먼저 프로필을 선택해 주세요.');
      const text = noteInput.value.trim();
      if (!text) return;
      state.notes.unshift({ id: uid(), authorId: me.id, text, createdAt: Date.now() });
      noteInput.value = '';
      document.getElementById('noteCount').textContent = '0 / 200';
      saveState();
      renderNotes();
      toast('익명 메시지를 남겼어요 💌');
    };

    function renderNotes() {
      const box = document.getElementById('notes');
      box.innerHTML = '';
      if (!state.notes.length) {
        box.innerHTML = `<div style="grid-column:1/-1;text-align:center;color:var(--muted);padding:12px">아직 익명 메시지가 없어요.</div>`;
        return;
      }
      state.notes.forEach((n) => {
        const div = document.createElement('div');
        div.className = 'note';
        div.innerHTML = `${escapeHtml(n.text)}${me && n.authorId === me.id ? '<button type="button" title="삭제">✕</button>' : ''}`;
        const del = div.querySelector('button');
        if (del) del.onclick = () => { state.notes = state.notes.filter((x) => x.id !== n.id); saveState(); renderNotes(); };
        box.appendChild(div);
      });
    }

    /* 8. 하단 2027 가족 기념일 달력 */
    function getAnniversaryMeta(item, todayStart) {
      const dayMs = 24 * 60 * 60 * 1000;
      const target = new Date(FAM_CAL_YEAR, item.month - 1, item.day).getTime();
      const diff = Math.round((target - todayStart) / dayMs);
      const ddayText = diff === 0 ? 'D-DAY' : (diff > 0 ? `D-${diff}` : `D+${Math.abs(diff)}`);
      const years = item.since ? FAM_CAL_YEAR - item.since : null;
      return { ddayText, years };
    }

    function renderFamilyCalendar() {
      const now = new Date();
      const todayStart = new Date(now.getFullYear(), now.getMonth(), now.getDate()).getTime();
      document.getElementById('famCalMonth').textContent = `${FAM_CAL_YEAR}년 ${famCalMonth + 1}월`;
      const firstDay = new Date(FAM_CAL_YEAR, famCalMonth, 1).getDay();
      const daysInMonth = new Date(FAM_CAL_YEAR, famCalMonth + 1, 0).getDate();
      const dows = ['일', '월', '화', '수', '목', '금', '토'].map((d) => `<div class="fam-cal-dow">${d}</div>`).join('');
      const blanks = Array.from({ length: firstDay }, () => '<div class="fam-cal-cell empty"></div>').join('');
      const cells = Array.from({ length: daysInMonth }, (_, idx) => {
        const day = idx + 1;
        const hits = ANNIVERSARIES.filter((a) => a.month === famCalMonth + 1 && a.day === day);
        const tags = hits.map((h) => {
          const meta = getAnniversaryMeta(h, todayStart);
          const yr = meta.years ? ` ${meta.years}주년` : '';
          return `<span class="fam-cal-tag">${h.icon} ${escapeHtml(h.label)}${yr}</span><span class="fam-cal-dday">${meta.ddayText}</span>`;
        }).join('');
        return `<div class="fam-cal-cell${hits.length ? ' has-anni' : ''}"><span class="fam-cal-num">${day}</span>${tags}</div>`;
      }).join('');
      document.getElementById('famCalGrid').innerHTML = dows + blanks + cells;
      document.getElementById('famCalLegend').innerHTML = ANNIVERSARIES.map((item) => {
        const meta = getAnniversaryMeta(item, todayStart);
        const yr = meta.years ? ` · ${meta.years}주년` : '';
        return `<span class="fam-cal-pill"><span>${item.icon}</span><span>2027.${item.month}/${item.day} ${escapeHtml(item.label)}${yr}</span><b>${meta.ddayText}</b></span>`;
      }).join('');
    }

    document.getElementById('famCalPrev').onclick = () => { famCalMonth = (famCalMonth + 11) % 12; renderFamilyCalendar(); };
    document.getElementById('famCalNext').onclick = () => { famCalMonth = (famCalMonth + 1) % 12; renderFamilyCalendar(); };

    /* 9. 사진 업로드 & 2026 달력 */
    function openFilePicker() {
      const input = document.getElementById('file');
      if (input) input.click();
    }
    document.getElementById('introUp').onclick = openFilePicker;
    document.getElementById('fabUp').onclick = openFilePicker;

    function chkUpload() {
      document.getElementById('upOk').disabled = !(pendingImg && pendingCat && pickedDate);
    }

    function compressDataUrl(dataUrl, maxSide = 1200, quality = 0.84) {
      return new Promise((resolve) => {
        const img = new Image();
        img.onload = () => {
          const scale = Math.min(1, maxSide / Math.max(img.width, img.height));
          const canvas = document.createElement('canvas');
          canvas.width = Math.max(1, Math.round(img.width * scale));
          canvas.height = Math.max(1, Math.round(img.height * scale));
          const ctx = canvas.getContext('2d');
          ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
          resolve(canvas.toDataURL('image/jpeg', quality));
        };
        img.onerror = () => resolve(dataUrl);
        img.src = dataUrl;
      });
    }

    document.getElementById('file').onchange = (e) => {
      const file = e.target.files && e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = async () => {
        pendingImg = await compressDataUrl(reader.result);
        document.getElementById('prev').src = pendingImg;
        document.getElementById('upMemo').value = '';
        renderUpChips();
        renderCal();
        chkUpload();
        document.getElementById('upov').classList.add('on');
      };
      reader.readAsDataURL(file);
      e.target.value = '';
    };

    document.getElementById('upx').onclick = () => document.getElementById('upov').classList.remove('on');
    document.getElementById('upov').onclick = (e) => { if (e.target.id === 'upov') e.target.classList.remove('on'); };

    function renderUpChips() {
      const box = document.getElementById('upChips');
      box.innerHTML = '';
      UP_CATS.forEach((c) => {
        const b = document.createElement('button');
        b.type = 'button';
        b.className = 'chip';
        b.textContent = c;
        b.setAttribute('aria-pressed', String(pendingCat === c));
        b.onclick = () => {
          pendingCat = c;
          document.getElementById('upBadge').textContent = c;
          renderUpChips();
          chkUpload();
        };
        box.appendChild(b);
      });
      document.getElementById('upBadge').textContent = pendingCat;
    }

    function renderCal() {
      document.getElementById('calTitle').textContent = `2026년 ${calMonth + 1}월`;
      const daysEl = document.getElementById('calDays');
      daysEl.classList.remove('slide-next', 'slide-prev');
      void daysEl.offsetWidth;
      if (calDir > 0) daysEl.classList.add('slide-next');
      if (calDir < 0) daysEl.classList.add('slide-prev');
      calDir = 0;

      const dows = ['일', '월', '화', '수', '목', '금', '토'].map((d) => `<i>${d}</i>`).join('');
      const firstDay = new Date(2026, calMonth, 1).getDay();
      const total = new Date(2026, calMonth + 1, 0).getDate();
      const blanks = Array.from({ length: firstDay }, () => '<span></span>').join('');
      const cells = Array.from({ length: total }, (_, idx) => {
        const day = idx + 1;
        const iso = `2026-${String(calMonth + 1).padStart(2, '0')}-${String(day).padStart(2, '0')}`;
        const sel = pickedDate === iso ? ' sel' : '';
        return `<button class="d${sel}" type="button" data-date="${iso}">${day}</button>`;
      }).join('');
      daysEl.innerHTML = dows + blanks + cells;
    }

    document.getElementById('calDays').onclick = (e) => {
      const b = e.target.closest('.d');
      if (!b) return;
      pickedDate = b.dataset.date;
      renderCal();
      chkUpload();
    };

    document.getElementById('calPrev').onclick = () => { calDir = -1; calMonth = (calMonth + 11) % 12; renderCal(); };
    document.getElementById('calNext').onclick = () => { calDir = 1; calMonth = (calMonth + 1) % 12; renderCal(); };

    document.getElementById('upOk').onclick = () => {
      if (!me) return toast('먼저 프로필을 선택해 주세요.');
      if (!pendingImg) return;
      state.photos.push({
        id: uid(),
        src: pendingImg,
        category: pendingCat,
        date: pickedDate,
        memo: document.getElementById('upMemo').value.trim(),
        authorId: me.id,
        authorEmoji: me.emoji,
        createdAt: Date.now(),
        reactions: [],
        comments: []
      });
      saveState();
      document.getElementById('upov').classList.remove('on');
      if (document.getElementById('intro').classList.contains('on')) enterMain();
      else renderAll();
      confetti();
      toast('소중한 2026년 추억을 저장했어요! 🎉');
    };

    function confetti() {
      const c = document.getElementById('conf');
      const ctx = c.getContext('2d');
      c.width = window.innerWidth;
      c.height = window.innerHeight;
      const colors = ['#6B2D31', '#C49A45', '#E88B8B', '#FBF0CC', '#88B4D8'];
      const parts = Array.from({ length: 80 }, () => ({
        x: Math.random() * c.width,
        y: -20 - Math.random() * 80,
        vx: (Math.random() - 0.5) * 5,
        vy: 3 + Math.random() * 4,
        s: 6 + Math.random() * 6,
        c: colors[Math.floor(Math.random() * colors.length)]
      }));
      let frame = 0;
      const tick = () => {
        ctx.clearRect(0, 0, c.width, c.height);
        parts.forEach((p) => { p.x += p.vx; p.y += p.vy; ctx.fillStyle = p.c; ctx.fillRect(p.x, p.y, p.s, p.s); });
        if (++frame < 75) requestAnimationFrame(tick);
        else ctx.clearRect(0, 0, c.width, c.height);
      };
      tick();
    }

    function uid() { return Math.random().toString(36).slice(2, 10) + Date.now().toString(36); }
    function escapeHtml(str) {
      return String(str).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;');
    }

    function renderAll() {
      document.getElementById('userChip').textContent = me ? `${me.emoji} ${me.label} (${me.age}세)` : '';
      renderStats();
      renderTabs();
      renderGrid();
      renderWishes();
      renderNotes();
      renderFamilyCalendar();
    }

    renderMembers();
    if (me) enterMain();
    else show('who');
    if (window.__FAMILY_CLOUD__) {
      window.__FAMILY_CLOUD__.init();
    }
  </script>
</body>
</html>
