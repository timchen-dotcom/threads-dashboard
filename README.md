<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>髮型設計師 Threads 100天貼文互動儀表板</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;700&display=swap" rel="stylesheet">
    <!-- Chosen Palette: Warm Neutrals (Stone, Amber) -->
    <!-- Application Structure Plan: An interactive dashboard design. Key components are a filter/search control panel, a dynamic card-based display for the 100-day plan, and a summary chart. This structure was chosen to transform a long, static table into an easily explorable and usable tool for hairstylists, allowing them to quickly find content ideas by type or keyword, which is more efficient than manual scrolling. -->
    <!-- Visualization & Content Choices: 1. 100-Day Plan (Table Data) -> Goal: Explore/Use -> Viz: Interactive Card List -> Interaction: Filter by type, Search by keyword, Copy content -> Justification: Breaks down overwhelming data into manageable, actionable pieces. 2. Content Type Distribution (Categorical Data) -> Goal: Understand Strategy -> Viz: Donut Chart (Chart.js) -> Interaction: Hover for details, Click to filter -> Justification: Provides a quick visual overview of the content balance and enhances interactivity. CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
    <style>
        body {
            font-family: 'Noto Sans TC', sans-serif;
        }
        .chart-container {
            position: relative;
            margin: auto;
            height: 320px;
            width: 100%;
            max-width: 320px;
        }
        .fade-in {
            animation: fadeIn 0.5s ease-in-out;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .filter-btn.active {
            transform: translateY(-2px);
            box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);
        }
    </style>
</head>
<body class="bg-stone-50 text-stone-800">

    <div class="container mx-auto p-4 sm:p-6 lg:p-8 max-w-7xl">
        
        <header class="text-center mb-8">
            <h1 class="text-3xl md:text-4xl font-bold text-amber-900">髮型設計師 Threads 100天貼文行動清單</h1>
            <p class="mt-2 text-lg text-stone-600">您的專屬互動式內容儀表板</p>
        </header>

        <main class="grid grid-cols-1 lg:grid-cols-12 gap-8">
            
            <aside class="lg:col-span-4 xl:col-span-3 p-6 bg-white rounded-2xl shadow-lg self-start sticky top-8">
                <h2 class="text-xl font-bold mb-4 text-center text-amber-800">內容策略總覽</h2>
                <div class="chart-container">
                    <canvas id="content-type-chart"></canvas>
                </div>
                <div class="mt-6">
                    <h3 class="text-lg font-bold mb-3 text-center text-amber-800">快速篩選</h3>
                     <div id="filter-container" class="flex flex-wrap gap-2 justify-center">
                     </div>
                </div>
                    <div class="mt-6">
                        <h3 class="text-lg font-bold mb-3 text-center text-amber-800">關鍵字搜尋</h3>
                        <div class="relative">
                            <input type="text" id="search-input" placeholder="例如：染髮、瀏海..." class="w-full px-4 py-2 border border-stone-300 rounded-full focus:ring-2 focus:ring-amber-500 focus:border-amber-500 transition">
                            <span class="absolute right-4 top-1/2 -translate-y-1/2 text-stone-400">🔍</span>
                        </div>
                    </div>
            </aside>

            <section class="lg:col-span-8 xl:col-span-9">
                <div id="post-container" class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-6">
                </div>
                <div id="no-results" class="hidden text-center py-16">
                    <p class="text-2xl text-stone-500">🙁</p>
                    <p class="mt-4 text-xl font-semibold text-stone-600">找不到符合的貼文</p>
                    <p class="text-stone-500">請試試看調整篩選條件或關鍵字</p>
                </div>
            </section>

        </main>
        
        <div id="copy-notification" class="fixed bottom-5 right-5 bg-green-500 text-white px-4 py-2 rounded-lg shadow-xl transition-transform translate-y-20 opacity-0">
            已成功複製貼文！📋
        </div>

    </div>

    <script>
        const postData = [
            { day: 1, type: '痛點', content: '每次洗頭都掉一大把頭髮？別再緊張了，其實正常掉髮量是...你知道嗎？#掉髮 #頭皮健康' },
            { day: 2, type: '情緒', content: '客人說要染『低調又不失質感』的髮色，我心裡想的是... 😂 #美髮師日常' },
            { day: 3, type: '乾貨', content: '拯救扁塌細軟髮！分享一個吹頭髮時的小技巧，讓你髮根瞬間蓬鬆！#吹頭髮教學 #髮根蓬鬆' },
            { day: 4, type: '價值', content: '別再亂買了！根據你的頭皮類型，教你挑選最適合的洗髮精。#髮品推薦 #頭皮護理' },
            { day: 5, type: '互動', content: '髮型設計師都怎麼面對奧客？留言告訴我你遇過最奇葩的客人經驗！😂 #設計師心聲' },
            { day: 6, type: '痛點', content: '染髮後髮色褪得超快，是不是只能認命了？其實有很多小撇步可以讓顏色更持久！#染髮保養 #褪色' },
            { day: 7, type: '導流', content: '最近很多人問我關於髮色的問題，我把近期作品都整理在 IG 了，有興趣的可以去看看！連結在個人檔案。#染髮作品集' },
            { day: 8, type: '價值', content: '手殘黨也能學會的 3 款約會編髮，讓你每天都像換了新髮型！#編髮教學 #約會髮型' },
            { day: 9, type: '情緒', content: '當客人拿出偶像劇男主角的照片說要剪一樣的髮型時... 😅 #剪髮人生' },
            { day: 10, type: '乾貨', content: '一張圖搞懂！圓臉、方臉、鵝蛋臉，最適合的瀏海是哪一種？#瀏海 #臉型' },
            { day: 11, type: '痛點', content: '燙髮後捲度總是睡醒就消失？別懷疑，你可能只是少了這個小步驟。#燙髮保養 #捲度' },
            { day: 12, type: '互動', content: '你最喜歡洗頭時，設計師用哪種洗髮精的味道？留言許願，說不定我會分享！#洗髮精 #香氣' },
            { day: 13, type: '價值', content: '拯救自然捲！這幾個居家護理小技巧，讓你告別毛躁獅子頭。#自然捲 #護髮' },
            { day: 14, type: '乾貨', content: '為什麼染髮前要先護髮？這篇文章告訴你，這樣做可以讓髮色更漂亮、髮質更健康！#染髮知識' },
            { day: 15, type: '導流', content: '你的髮質有救嗎？想預約嗎？直接私訊我的 IG，或點我個人檔案的連結！💇‍♀️ #預約 #髮型改造' },
            { day: 16, type: '情緒', content: '美髮師最討厭聽到客人說...？我覺得是『就修一點點就好』，你們覺得呢？#設計師心聲' },
            { day: 17, type: '價值', content: '不用花錢買電棒！用吹風機也能做出漂亮的內彎捲度，我來教你！#吹風機教學 #捲髮' },
            { day: 18, type: '痛點', content: '髮尾分岔多到像稻草，是剪掉就好還是有其他方法？留言告訴我你的困擾！#髮尾分岔 #修護' },
            { day: 19, type: '互動', content: '你最愛的髮型設計師是哪一位？歡迎分享，互相交流學習！#髮型靈感 #交流' },
            { day: 20, type: '乾貨', content: '護髮產品是每天用還是每週用？一次搞懂正確的護髮頻率！#護髮知識 #髮質' },
            { day: 21, type: '情緒', content: '剪完瀏海覺得超滿意，結果一吹風就全往上飄…誰懂這種崩潰感？！ 😩 #瀏海 #崩潰' },
            { day: 22, type: '價值', content: '拯救染燙受損髮！5 個居家護髮小秘訣，讓你的髮質重返健康光澤！#受損髮 #護髮' },
            { day: 23, type: '痛點', content: '頭皮屑狂掉，是不是因為洗不乾淨？其實可能是這個原因…#頭皮屑 #頭皮問題' },
            { day: 24, type: '互動', content: '如果有機會讓我幫你設計髮型，你最想嘗試什麼風格？#髮型風格 #許願' },
            { day: 25, type: '乾貨', content: '為什麼設計師總說要用『冷風』吹頭髮？原來是因為這個原因！#吹頭髮技巧 #冷風' },
            { day: 26, type: '價值', content: '拯救布丁頭！居家補染小技巧，讓你撐到下次去髮廊！#布丁頭 #補染教學' },
            { day: 27, type: '導流', content: 'IG 限動有新髮型投票！快去我的個人檔案點擊連結，看看大家最愛的髮型是哪一種！#IG #髮型投票' },
            { day: 28, type: '情緒', content: '剪完頭髮的那一刻，感覺全世界都在對我微笑！😊 #髮型改造 #自信' },
            { day: 29, type: '痛點', content: '為什麼用髮蠟總是抓不出想要的線條？可能是你的髮質不適合這款！#髮蠟 #造型' },
            { day: 30, type: '互動', content: '除了染燙，你覺得髮型師最厲害的技術是什麼？留言分享你的看法！#美髮技術 #看法' },
            { day: 31, type: '乾貨', content: '染髮前後要注意什麼？這篇懶人包請先收藏起來！下次染髮直接給設計師看就對了！#染髮懶人包 #收藏' },
            { day: 32, type: '價值', content: '燙髮失敗了怎麼辦？別急著剪掉，設計師教你如何在家拯救！#燙髮失敗 #補救' },
            { day: 33, type: '情緒', content: '遇到客人指定要剪『辛普森家庭』的髮型，我該怎麼辦... 😱 #美髮師日常 #搞笑' },
            { day: 34, type: '痛點', content: '睡醒頭髮總是亂翹，怎麼整理都沒用？可能是因為你睡覺時沒做這件事！#頭髮亂翹 #整理' },
            { day: 35, type: '互動', content: '你最喜歡去髮廊的哪個環節？洗髮、護髮、還是按摩？ #美髮服務 #體驗' },
            { day: 36, type: '乾貨', content: '什麼是「髮質檢測」？設計師都看哪些細節？這篇文章帶你了解！#髮質檢測 #專業知識' },
            { day: 37, type: '價值', content: '一款適合你的髮型，可以讓你視覺上減齡 5 歲！#減齡髮型 #顯年輕' },
            { day: 38, type: '痛點', content: '髮質差到分岔、斷裂？其實你可能忽略了這個最關鍵的護髮步驟！#護髮 #分岔' },
            { day: 39, type: '導流', content: '更多髮型搭配的小技巧，我整理成精選放在 IG 了，點我個人檔案的連結！#IG精選 #髮型技巧' },
            { day: 40, type: '情緒', content: '看到客人剪完頭髮自信滿滿的笑容，就是我工作的最大動力！💪 #美髮師的快樂' },
            { day: 41, type: '乾貨', content: '燙髮後的正確洗護方式，這 3 點千萬不能忽略！#燙髮護理 #捲度' },
            { day: 42, type: '價值', content: '拯救頭髮扁塌！三款讓你髮量看起來變多的髮型推薦！#髮量 #髮型推薦' },
            { day: 43, type: '痛點', content: '為什麼我的頭皮總是出油？可能是因為你的飲食習慣出問題了！#頭皮出油 #飲食' },
            { day: 44, type: '互動', content: '髮型設計師最需要具備什麼特質？留言告訴我你的看法！#髮型師 #特質' },
            { day: 45, type: '乾貨', content: '染髮顏色可以持久一年的秘密：其實是這個日常保養小習慣！#染髮持久 #保養' },
            { day: 46, type: '情緒', content: '當客人說『剪完感覺頭變好輕』，我都會忍不住偷笑… 😉 #有趣時刻 #工作日常' },
            { day: 47, type: '價值', content: '告別髮型尷尬期！教你如何用一些小工具，讓頭髮長長也能超有型！#髮型尷尬期 #整理' },
            { day: 48, type: '痛點', content: '為什麼染完的髮色總是跟色卡不一樣？這篇文章告訴你，髮質是關鍵！#染髮 #色卡' },
            { day: 49, type: '導流', content: '想變換髮型嗎？直接私訊我的 IG 預約，或點我個人檔案的連結！💇‍♀️ #預約 #換髮型' },
            { day: 50, type: '互動', content: '髮型設計師最常被問到的問題是什麼？留言告訴我，我來幫你解答！#QandA #髮型問題' },
            { day: 51, type: '乾貨', content: '燙髮後多久可以洗頭？這個問題其實沒有標準答案，讓專業的來告訴你！#燙髮 #洗頭' },
            { day: 52, type: '價值', content: '髮型改造 Before & After！看完這篇，你也會想來個大變身！#改造 #前後對比' },
            { day: 53, type: '痛點', content: '剪完頭髮回家就變形？可能是你吹頭髮的方式錯了！#剪髮 #吹整' },
            { day: 54, type: '情緒', content: '週末加班，看到客人睡著，我都會忍不住幫他蓋個小毯子… 💖 #溫馨時刻 #美髮師的溫柔' },
            { day: 55, type: '互動', content: '你心目中的「髮神」是誰？留言告訴我，並說明原因！#髮神 #偶像' },
            { day: 56, type: '乾貨', content: '染髮前洗頭還是不洗頭？這個問題有標準答案！ #染髮 #洗頭' },
            { day: 57, type: '價值', content: '拯救細軟髮！教你用一些小工具，讓髮量看起來多一倍！#細軟髮 #髮量' },
            { day: 58, type: '痛點', content: '為什麼我染髮總是被說像布丁頭？可能你選的顏色不適合！#布丁頭 #染髮' },
            { day: 59, type: '導流', content: '想看更多我的染髮作品嗎？IG 精選動態有超多作品可以參考，連結在個人檔案！#染髮作品 #靈感' },
            { day: 60, type: '互動', content: '你會為了髮型而改變穿衣風格嗎？留言分享你的經驗！#髮型 #穿搭' },
            { day: 61, type: '乾貨', content: '剪短髮後如何整理？這幾個吹整小技巧讓你每天都像剛從髮廊出來！#短髮整理 #吹整' },
            { day: 62, type: '價值', content: '燙一個髮型可以用多久？其實只要掌握這 3 個小撇步，就能延長捲度的壽命！#燙髮壽命 #保養' },
            { day: 63, type: '痛點', content: '燙完頭髮卻捲得像大媽？可能是設計師沒有根據你的臉型做調整！#燙髮失敗 #臉型' },
            { day: 64, type: '情緒', content: '客人說『頭髮是我的第二張臉』，我每天都在為人家的臉工作，壓力好大！🤯 #美髮師心聲' },
            { day: 65, type: '互動', content: '除了髮型，你覺得還有什麼可以改變一個人的氣質？留言分享你的看法！#氣質 #改變' },
            { day: 66, type: '乾貨', content: '染髮後頭皮刺痛怎麼辦？分享幾個急救小撇步，減輕你的不適感！#頭皮刺痛 #染髮' },
            { day: 67, 'type': '價值', content: '拯救瀏海尷尬期！這幾款簡單的瀏海整理法，讓你不再手足無措！#瀏海 #尷尬期' },
            { day: 68, type: '痛點', content: '染完頭髮顏色超快掉，是用了不適合的洗髮精嗎？#洗髮精 #染髮' },
            { day: 69, type: '導流', content: '想預約嗎？直接私訊我的 IG，或點我個人檔案的連結！💇‍♀️ #預約 #髮型設計師' },
            { day: 70, type: '情緒', content: '美髮師最愛聽到客人說…『這次剪得我超滿意！』這種被肯定的感覺，超讚！👍 #美髮師的驕傲 #肯定' },
            { day: 71, type: '乾貨', content: '染髮前洗頭還是不洗頭？這個問題的答案其實是… #染髮 #洗頭' },
            { day: 72, type: '價值', content: '拯救分岔髮！5 個居家小秘訣，讓你的髮尾不再炸毛！#髮尾分岔 #修護' },
            { day: 73, type: '痛點', content: '頭髮總是毛躁沒光澤，是不是因為頭髮太乾？其實是你的護髮方式錯了！#毛躁 #護髮' },
            { day: 74, type: '互動', content: '你最喜歡哪種髮廊氛圍？留言分享，說不定我們是同好！#髮廊 #氛圍' },
            { day: 75, type: '乾貨', content: '為什麼染髮後的頭髮會變得比較乾燥？這篇文章告訴你背後的原因！#染髮 #乾燥' },
            { day: 76, type: '價值', content: '拯救頭髮扁塌！這幾款髮型讓你視覺上髮量多一倍！#髮量 #髮型' },
            { day: 77, type: '痛點', content: '為什麼我的頭皮總是出油？可能是因為你忽略了這個頭皮保養的關鍵！#頭皮出油 #保養' },
            { day: 78, type: '導流', content: '想看更多短髮作品嗎？我的 IG 有超多不同風格的短髮設計，連結在個人檔案！#短髮 #靈感' },
            { day: 79, type: '情緒', content: '美髮師最怕客人說…『我只想修剪一下』，結果剪了一個小時… 😵 #美髮師日常 #搞笑' },
            { day: 80, type: '互動', content: '如果可以染一個夢幻髮色，你最想染什麼顏色？#夢幻髮色 #許願' },
            { day: 81, type: '乾貨', content: '染髮後要用什麼洗髮精？這篇文章告訴你，選對洗髮精可以讓髮色更持久！#染髮洗髮精 #保養' },
            { day: 82, type: '價值', content: '拯救布丁頭！居家補染小技巧，讓你撐到下次去髮廊！#補染 #布丁頭' },
            { day: 83, type: '痛點', content: '燙髮後髮質變差？可能是因為你忽略了燙髮後的護理！#燙髮 #護理' },
            { day: 84, type: '情緒', content: '聽到客人說『髮型超好看，朋友都說變年輕了！』，這就是我最大的成就感！✨ #成就感 #美髮師的快樂' },
            { day: 85, type: '互動', content: '除了髮型，你覺得還有什麼可以讓一個人看起來更有精神？留言分享！#精神 #改變' },
            { day: 86, type: '乾貨', content: '吹風機的正確拿法，這篇文章教你如何讓吹整更輕鬆！#吹風機 #吹整' },
            { day: 87, type: '價值', content: '拯救自然捲！教你用一些小工具，讓髮型更服貼！#自然捲 #服貼' },
            { day: 88, type: '痛點', content: '染髮後頭髮總是毛躁沒光澤，是不是因為頭髮太乾？#染髮 #毛躁' },
            { day: 89, type: '導流', content: '想看更多我的髮型作品嗎？IG 精選動態有超多作品可以參考，連結在個人檔案！#髮型作品 #靈感' },
            { day: 90, type: '互動', content: '大家會因為什麼原因而換髮型？留言分享你的故事！#換髮型 #故事' },
            { day: 91, type: '乾貨', content: '燙髮的種類這麼多，你分得清楚嗎？一次搞懂熱塑燙、冷燙、溫塑燙的差別！#燙髮知識 #種類' },
            { day: 92, type: '價值', content: '拯救分岔髮！5 個居家小秘訣，讓你的髮尾不再炸毛！#髮尾分岔 #修護' },
            { day: 93, type: '痛點', content: '為什麼染完頭髮顏色超快掉，是用了不適合的洗髮精嗎？#染髮 #洗髮精' },
            { day: 94, type: '情緒', content: '我是美髮師，我最怕聽到客人說…『隨便剪，但要剪得好看！』 🫠 #設計師心聲 #心聲' },
            { day: 95, type: '互動', content: '你最喜歡哪種髮廊氛圍？留言分享，說不定我們是同好！#髮廊 #氛圍' },
            { day: 96, type: '乾貨', content: '染髮後頭皮刺痛怎麼辦？分享幾個急救小撇步，減輕你的不適感！#頭皮刺痛 #染髮' },
            { day: 97, type: '價值', content: '拯救瀏海尷尬期！這幾款簡單的瀏海整理法，讓你不再手足無措！#瀏海 #整理' },
            { day: 98, type: '痛點', content: '染完頭髮後，髮色總是跟色卡不一樣，是怎麼回事？#染髮 #色卡' },
            { day: 99, type: '導流', content: '想預約嗎？直接私訊我的 IG，或點我個人檔案的連結！💇‍♀️ #預約 #髮型設計師' },
            { day: 100, type: '總結', content: '感謝這 100 天的陪伴！之後會持續分享更多美髮小知識和日常。如果喜歡我的內容，記得追蹤我喔！#美髮小知識 #感謝' }
        ];

        const typeColors = {
            '痛點': { bg: 'bg-red-100', text: 'text-red-800', border: 'border-red-300', chart: '#FECACA' },
            '情緒': { bg: 'bg-blue-100', text: 'text-blue-800', border: 'border-blue-300', chart: '#DBEAFE' },
            '乾貨': { bg: 'bg-sky-100', text: 'text-sky-800', border: 'border-sky-300', chart: '#BAE6FD' },
            '價值': { bg: 'bg-emerald-100', text: 'text-emerald-800', border: 'border-emerald-300', chart: '#A7F3D0' },
            '互動': { bg: 'bg-amber-100', text: 'text-amber-800', border: 'border-amber-300', chart: '#FDE68A' },
            '導流': { bg: 'bg-purple-100', text: 'text-purple-800', border: 'border-purple-300', chart: '#E9D5FF' },
            '總結': { bg: 'bg-stone-200', text: 'text-stone-800', border: 'border-stone-400', chart: '#E7E5E4' },
        };

        let chartInstance = null;
        let currentFilterType = 'all';
        let currentSearchTerm = '';

        document.addEventListener('DOMContentLoaded', () => {
            renderChart();
            renderFilterButtons();
            renderPosts();
            
            const searchInput = document.getElementById('search-input');
            searchInput.addEventListener('input', (e) => {
                currentSearchTerm = e.target.value.toLowerCase();
                renderPosts();
            });
        });

        function renderFilterButtons() {
            const filterContainer = document.getElementById('filter-container');
            const types = ['all', ...Object.keys(typeColors)];
            
            types.forEach(type => {
                const isAllButton = type === 'all';
                const color = isAllButton ? { bg: 'bg-amber-700', text: 'text-white', border: 'border-amber-800' } : typeColors[type];
                const button = document.createElement('button');
                button.textContent = isAllButton ? '全部顯示' : type;
                button.dataset.type = type;
                button.className = `filter-btn px-3 py-1 text-sm font-medium rounded-full border transition-all duration-200 ${color.bg} ${color.text} ${color.border} ${isAllButton ? 'active' : ''}`;
                
                button.addEventListener('click', () => {
                    currentFilterType = type;
                    document.querySelectorAll('.filter-btn').forEach(btn => btn.classList.remove('active', 'bg-amber-700', 'text-white', 'border-amber-800'));
                    
                    const activeBtn = document.querySelector(`.filter-btn[data-type="${type}"]`);
                    if(isAllButton) {
                        activeBtn.classList.add('active', 'bg-amber-700', 'text-white', 'border-amber-800');
                    } else {
                        activeBtn.classList.add('active');
                    }
                    
                    renderPosts();
                    updateChartHighlight();
                });
                filterContainer.appendChild(button);
            });
        }

        function renderPosts() {
            const container = document.getElementById('post-container');
            const noResults = document.getElementById('no-results');
            container.innerHTML = '';

            const filteredData = postData.filter(post => {
                const typeMatch = currentFilterType === 'all' || post.type === currentFilterType;
                const searchMatch = post.content.toLowerCase().includes(currentSearchTerm);
                return typeMatch && searchMatch;
            });

            if (filteredData.length === 0) {
                noResults.classList.remove('hidden');
            } else {
                noResults.classList.add('hidden');
            }

            filteredData.forEach(post => {
                const color = typeColors[post.type] || typeColors['總結'];

                const cardDiv = document.createElement('div');
                cardDiv.className = `bg-white rounded-xl shadow-md p-5 flex flex-col h-full hover:shadow-xl hover:-translate-y-1 transition-all duration-300 fade-in`;

                const headerDiv = document.createElement('div');
                headerDiv.className = `flex justify-between items-start mb-3`;

                const daySpan = document.createElement('span');
                daySpan.className = `font-bold text-lg text-amber-800`;
                daySpan.textContent = `Day ${post.day}`;
                headerDiv.appendChild(daySpan);

                const typeSpan = document.createElement('span');
                typeSpan.className = `text-xs font-semibold px-2 py-1 rounded-full ${color.bg} ${color.text}`;
                typeSpan.textContent = post.type;
                headerDiv.appendChild(typeSpan);

                const contentP = document.createElement('p');
                contentP.className = `text-stone-700 flex-grow mb-4`;
                contentP.innerHTML = post.content.replace(/#\w+/g, '<span class="text-amber-600 font-medium">$&</span>');

                const copyButton = document.createElement('button');
                copyButton.className = `copy-btn mt-auto w-full text-center bg-stone-100 text-stone-600 hover:bg-amber-100 hover:text-amber-800 font-semibold py-2 px-4 rounded-lg transition duration-200`;
                copyButton.textContent = '複製貼文點子 💡';
                copyButton.dataset.content = post.content;
                copyButton.addEventListener('click', (e) => {
                    const contentToCopy = e.target.dataset.content;
                    const tempTextArea = document.createElement('textarea');
                    tempTextArea.value = contentToCopy;
                    document.body.appendChild(tempTextArea);
                    tempTextArea.select();
                    document.execCommand('copy');
                    document.body.removeChild(tempTextArea);
                    
                    showCopyNotification();
                });

                cardDiv.appendChild(headerDiv);
                cardDiv.appendChild(contentP);
                cardDiv.appendChild(copyButton);

                container.appendChild(cardDiv);
            });
        }
        
        function showCopyNotification() {
            const notification = document.getElementById('copy-notification');
            notification.classList.remove('translate-y-20', 'opacity-0');
            notification.classList.add('translate-y-0', 'opacity-100');
            setTimeout(() => {
                notification.classList.add('translate-y-20', 'opacity-0');
                notification.classList.remove('translate-y-0', 'opacity-100');
            }, 2000);
        }

        function renderChart() {
            const ctx = document.getElementById('content-type-chart').getContext('2d');
            const typeCounts = postData.reduce((acc, post) => {
                acc[post.type] = (acc[post.type] || 0) + 1;
                return acc;
            }, {});

            const labels = Object.keys(typeCounts);
            const data = Object.values(typeCounts);
            const backgroundColors = labels.map(label => typeColors[label].chart);

            chartInstance = new Chart(ctx, {
                type: 'doughnut',
                data: {
                    labels: labels,
                    datasets: [{
                        label: '貼文數量',
                        data: data,
                        backgroundColor: backgroundColors,
                        borderColor: 'rgba(255, 255, 255, 0.8)',
                        borderWidth: 3,
                        hoverOffset: 10
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    cutout: '65%',
                    plugins: {
                        legend: {
                            position: 'bottom',
                            labels: {
                                padding: 15,
                                font: {
                                    size: 12,
                                    family: "'Noto Sans TC', sans-serif"
                                }
                            }
                        },
                        tooltip: {
                             callbacks: {
                                 label: function(context) {
                                     let label = context.label || '';
                                     if (label) {
                                         label += ': ';
                                     }
                                     if (context.parsed !== null) {
                                         label += context.parsed + ' 篇';
                                     }
                                     return label;
                                 }
                             }
                        }
                    },
                    onClick: (event, elements) => {
                        if (elements.length > 0) {
                            const clickedLabel = chartInstance.data.labels[elements[0].index];
                            const filterButton = document.querySelector(`.filter-btn[data-type="${clickedLabel}"]`);
                            if (filterButton) {
                                filterButton.click();
                            }
                        }
                    }
                }
            });
        }

        function updateChartHighlight() {
            if (!chartInstance) return;
            
            const activeIndex = chartInstance.data.labels.indexOf(currentFilterType);
            
            chartInstance.data.datasets[0].borderWidth = chartInstance.data.labels.map((_, i) => 
                (currentFilterType === 'all' || i === activeIndex) ? 3 : 1
            );
            chartInstance.data.datasets[0].borderColor = chartInstance.data.labels.map((_, i) => 
                (currentFilterType !== 'all' && i === activeIndex) ? '#ca8a04' : 'rgba(255, 255, 255, 0.8)'
            );
            
            chartInstance.update();
        }

    </script>
</body>
</html>
