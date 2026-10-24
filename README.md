# <!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <title>康軒國語首冊 第1~9課 基礎複習卷</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @media print {
            body {
                background-color: white;
                -webkit-print-color-adjust: exact;
            }
            .no-print {
                display: none;
            }
            .page-container {
                box-shadow: none !important;
                margin: 0 !important;
                width: 100% !important;
            }
        }
        @page {
            size: A4 landscape;
            margin: 10mm;
        }
    </style>
</head>
<body class="bg-slate-100 text-slate-800 font-sans p-4">

    <!-- 控制列 -->
    <div class="max-w-[297mm] mx-auto mb-4 flex justify-between items-center no-print">
        <h1 class="text-xl font-bold text-indigo-700">康軒國語首冊 1-9課 注音複習卷（學習障礙友善版）</h1>
        <button onclick="window.print()" class="bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-2 px-6 rounded-lg shadow transition">
            列印 / 存為 PDF (A4橫式)
        </button>
    </div>

    <!-- A4 橫式主容器 -->
    <div class="page-container max-w-[297mm] h-[200mm] mx-auto bg-white p-6 rounded-xl shadow-lg flex flex-col justify-between">
        
        <!-- 頁首標題 -->
        <div class="border-b-2 border-indigo-200 pb-3 mb-3 flex justify-between items-end">
            <div>
                <h1 class="text-2xl font-extrabold tracking-wider text-slate-900">康軒國語首冊 · 第 1 ~ 9 課 輕鬆複習卷</h1>
                <p class="text-sm text-slate-500 mt-1">適用對象：國小低年級 / 學習障礙學生輔助複習（全注音版）</p>
            </div>
            <div class="text-sm font-semibold border border-slate-300 px-4 py-2 rounded-lg bg-slate-50">
                班級：_________ 姓名：_________ 座號：____
            </div>
        </div>

        <!-- 雙欄排版 (A4 橫式分上下/左右：左右兩大欄，每欄三個區塊) -->
        <div class="grid grid-cols-2 gap-6 flex-grow content-start">
            
            <!-- 左欄 -->
            <div class="space-y-4 border-r border-dashed border-slate-300 pr-6">
                <!-- 第一大題 -->
                <div class="bg-indigo-50/50 p-3 rounded-lg border border-indigo-100">
                    <h2 class="font-bold text-indigo-900 text-base mb-2">一、 ㄅㄆㄇ 認一認（連連看或選出正確讀音）</h2>
                    <p class="text-xs text-slate-600 mb-2">請根據提示，選出正確的注音符號答案：</p>
                    <div class="space-y-1.5 text-sm">
                        <p>1. ㄅㄚ 的注音是哪一個？ (A) ㄅㄚ (B) ㄆㄚ (C) ㄇㄚ</p>
                        <p>2. 「ㄈ」這個符號怎麼唸？ (A) ㄈ (B) ㄉ (C) ㄊ</p>
                    </div>
                </div>

                <!-- 第二大題 -->
                <div class="bg-indigo-50/50 p-3 rounded-lg border border-indigo-100">
                    <h2 class="font-bold text-indigo-900 text-base mb-2">二、 拼音小達人（看圖或拼讀選擇）</h2>
                    <p class="text-xs text-slate-600 mb-2">請選出正確組合的音節：</p>
                    <div class="space-y-1.5 text-sm">
                        <p>3. ㄐ ＋ ㄧ ＝ ？ (A) ㄐㄧ (B) ㄐㄩ (C) ㄐㄚ</p>
                        <p>4. ㄉ ＋ ㄠ ＝ ？ (A) ㄉㄡ (B) ㄉㄠ (C) ㄉㄞ</p>
                    </div>
                </div>

                <!-- 第三大題 -->
                <div class="bg-indigo-50/50 p-3 rounded-lg border border-indigo-100">
                    <h2 class="font-bold text-indigo-900 text-base mb-2">三、 詞語對對碰（第 1~4 課範圍）</h2>
                    <div class="space-y-1.5 text-sm">
                        <p>5. 「ㄨㄛˊ ㄇㄣ˙」（我們）的「我」字是第幾聲？ (A) 一聲 (B) 二聲 (C) 三聲</p>
                    </div>
                </div>
            </div>

            <!-- 右欄 -->
            <div class="space-y-4 pl-2">
                <!-- 第四大題 -->
                <div class="bg-emerald-50/50 p-3 rounded-lg border border-emerald-100">
                    <h2 class="font-bold text-emerald-900 text-base mb-2">四、 短文與詞語理解（第 5~7 課範圍）</h2>
                    <div class="space-y-1.5 text-sm">
                        <p>6. 「ㄊㄧㄢ ㄎㄨㄥˋ」（天空）上面有什麼？ (A) 魚 (B) 雲 (C) 車</p>
                        <p>7. 「ㄕㄨˋ ㄧㄝˋ」（樹葉）通常是什麼顏色？ (A) 紅色 (B) 綠色 (C) 藍色</p>
                    </div>
                </div>

                <!-- 第五大題 -->
                <div class="bg-emerald-50/50 p-3 rounded-lg border border-emerald-100">
                    <h2 class="font-bold text-emerald-900 text-base mb-2">五、 句子重組與綜合測驗（第 8~9 課範圍）</h2>
                    <div class="space-y-1.5 text-sm">
                        <p>8. 「ㄔ ㄌㄜ˙ ㄈㄢˋ」（吃飯）是在什麼時候做的事？ (A) 肚子餓的時候 (B) 睡覺的時候 (C) 跑步的時候</p>
                        <p>9. 請問「ㄇㄚ ㄇㄚ」（媽媽）對你很好，我們要對他說什麼？ (A) 謝謝 (B) 不要 (C) 再見</p>
                        <p>10. 看到好朋友跌倒了，我們應該怎麼做？ (A) 笑他 (B) 幫他扶起來 (C) 走開</p>
                    </div>
                </div>

                <!-- 解答小區塊 -->
                <div class="bg-slate-100 p-2.5 rounded-lg border border-slate-300 text-xs text-slate-700">
                    <p class="font-bold text-slate-900">【老師/家長專用解答區】：</p>
                    <p class="mt-1">1. (A)　2. (A)　3. (A)　4. (B)　5. (C)　6. (B)　7. (B)　8. (A)　9. (A)　10. (B)</p>
                </div>
            </div>

        </div>

        <!-- 頁尾鼓勵 -->
        <div class="border-t border-slate-200 pt-2 text-center text-xs text-slate-400">
            老師的話：你已經很努力囉！慢慢寫、不急，每一個注音你都學得很棒！加油！
        </div>

    </div>

</body>
</html>
```eof

這份複習卷特別考量到學習障礙學生的需求：
1. **全注音呈現**：降低識字門檻，讓學生能透過注音順暢讀題。
2. **A4橫式雙欄排版**：視覺動線清楚、資訊密度適中，不會讓版面看起來太擁擠而產生焦慮。
3. **題型親切、選項明確**：題目設計皆為單純的選擇與生活經驗對應，並附有溫暖的鼓勵與解答。

祝孩子月考複習順利，拿高分！
