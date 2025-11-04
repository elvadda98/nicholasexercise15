<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vocabulary Game: Cultural & Everyday Terms</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #6a93cb 0%, #a4bfef 100%);
            min-height: 100vh;
            padding: 20px;
            color: #2c3e50;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .container {
            max-width: 1000px;
            width: 100%;
            background: white;
            border-radius: 20px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.2);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            padding: 30px;
            text-align: center;
            position: relative;
        }

        .header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
            position: relative;
            z-index: 1;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }

        .header p {
            font-size: 1.2em;
            opacity: 0.9;
            position: relative;
            z-index: 1;
        }

        .nav-buttons {
            display: flex;
            justify-content: center;
            gap: 10px;
            padding: 20px;
            background: #f8f9fa;
            flex-wrap: wrap;
        }

        .nav-btn {
            padding: 12px 24px;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }

        .nav-btn.active {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(74, 111, 165, 0.4);
        }

        .nav-btn:not(.active) {
            background: white;
            color: #666;
        }

        .nav-btn:hover:not(.active) {
            background: #e9ecef;
            transform: translateY(-1px);
        }

        .game-section {
            display: none;
            padding: 30px;
            min-height: 400px;
        }

        .game-section.active {
            display: block;
            animation: fadeIn 0.5s ease-in;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .word-bank {
            background: linear-gradient(135deg, #f5f7fa, #e8f4f2);
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 25px;
            border: 2px solid #4a6fa5;
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.2);
        }

        .word-bank h3 {
            color: #4a6fa5;
            margin-bottom: 15px;
            text-align: center;
            font-size: 1.4em;
        }

        .word-options {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            justify-content: center;
        }

        .word-option {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            padding: 10px 18px;
            border-radius: 20px;
            font-weight: bold;
            font-size: 16px;
            box-shadow: 0 3px 10px rgba(74, 111, 165, 0.3);
            transition: all 0.3s ease;
            cursor: default;
        }

        .word-option:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(74, 111, 165, 0.4);
        }

        .question {
            background: #f8f9fa;
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 20px;
            border-left: 5px solid #4a6fa5;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
        }

        .question h3 {
            color: #4a6fa5;
            margin-bottom: 15px;
            font-size: 1.3em;
        }

        .fill-blank {
            background: #fff;
            border: 2px solid #ddd;
            border-radius: 8px;
            padding: 8px 12px;
            font-size: 16px;
            margin: 0 5px;
            min-width: 120px;
            transition: border-color 0.3s ease;
        }

        .fill-blank.correct {
            border-color: #4CAF50;
            background: #e8f5e8;
        }

        .fill-blank.incorrect {
            border-color: #f44336;
            background: #ffeaea;
        }

        .options {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-top: 15px;
        }

        .option {
            padding: 15px 20px;
            border: 2px solid #ddd;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            background: white;
            text-align: center;
            font-weight: 500;
        }

        .option:hover {
            border-color: #4a6fa5;
            transform: translateY(-2px);
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.2);
        }

        .option.selected {
            background: #4a6fa5;
            color: white;
            border-color: #4a6fa5;
        }

        .option.correct {
            background: #4CAF50;
            color: white;
            border-color: #4CAF50;
        }

        .option.incorrect {
            background: #f44336;
            color: white;
            border-color: #f44336;
        }

        .matching-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin-top: 20px;
        }

        .match-column h4 {
            text-align: center;
            margin-bottom: 15px;
            color: #4a6fa5;
            font-size: 1.2em;
        }

        .match-item {
            padding: 15px;
            margin: 8px 0;
            border: 2px solid #ddd;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            background: white;
            text-align: center;
            font-weight: 500;
        }

        .match-item:hover {
            border-color: #4a6fa5;
            transform: translateY(-1px);
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.2);
        }

        .match-item.selected {
            background: #e8f4f2;
            border-color: #4a6fa5;
        }

        .match-item.matched {
            background: #4CAF50;
            color: white;
            border-color: #4CAF50;
            cursor: default;
        }

        .check-btn {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            margin: 20px auto;
            display: block;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.3);
        }

        .check-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(74, 111, 165, 0.4);
        }

        .reset-btn {
            background: linear-gradient(135deg, #f44336, #ff7961);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            margin: 10px auto;
            display: block;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(244, 67, 54, 0.3);
        }

        .reset-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(244, 67, 54, 0.4);
        }

        .feedback {
            margin-top: 15px;
            padding: 15px;
            border-radius: 10px;
            font-weight: bold;
            text-align: center;
            animation: slideIn 0.3s ease;
        }

        @keyframes slideIn {
            from { transform: translateX(-20px); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }

        .feedback.correct {
            background: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }

        .feedback.incorrect {
            background: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }

        .score {
            position: fixed;
            top: 20px;
            right: 20px;
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            padding: 15px 20px;
            border-radius: 25px;
            font-weight: bold;
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.3);
            z-index: 1000;
        }

        .icon {
            font-size: 24px;
            margin-right: 10px;
            vertical-align: middle;
        }

        /* Vocabulary List Styles */
        .vocabulary-list {
            padding: 20px;
        }

        .vocabulary-item {
            margin-bottom: 25px;
            padding: 20px;
            border-radius: 10px;
            background: #f8f9fa;
            box-shadow: 0 4px 10px rgba(0,0,0,0.05);
        }

        .vocabulary-item h3 {
            color: #4a6fa5;
            margin-bottom: 10px;
            font-size: 1.4em;
            border-bottom: 2px solid #4a6fa5;
            padding-bottom: 8px;
        }

        .vocabulary-item p {
            margin-bottom: 8px;
            line-height: 1.6;
        }

        .example {
            font-style: italic;
            color: #555;
            padding-left: 15px;
            border-left: 3px solid #4a6fa5;
            margin-top: 10px;
        }

        @media (max-width: 768px) {
            .matching-container {
                grid-template-columns: 1fr;
                gap: 20px;
            }
            
            .nav-buttons {
                flex-direction: column;
                align-items: center;
            }
            
            .nav-btn {
                width: 200px;
            }
            
            .score {
                position: static;
                margin: 20px auto;
                display: block;
                width: fit-content;
            }
        }
    </style>
</head>
<body>
    <div class="score">Score: <span id="score">0</span>/12</div>
    
    <div class="container">
        <div class="header">
            <h1><i class="fas fa-book icon"></i> Vocabulary Game: Cultural & Everyday Terms</h1>
            <p>Test your knowledge of these English words and expressions!</p>
        </div>

        <div class="nav-buttons">
            <button class="nav-btn active" onclick="showSection('vocabulary')">Vocabulary List</button>
            <button class="nav-btn" onclick="showSection('fill-gaps')">Fill in the Gaps</button>
            <button class="nav-btn" onclick="showSection('matching')">Match Definitions</button>
            <button class="nav-btn" onclick="showSection('multiple-choice')">Multiple Choice</button>
        </div>

        <!-- Vocabulary List Section -->
        <div id="vocabulary" class="game-section active">
            <h2 style="text-align: center; margin-bottom: 20px; color: #4a6fa5;">Vocabulary Explanations</h2>
            
            <div class="vocabulary-list">
                <div class="vocabulary-item">
                    <h3>westerners</h3>
                    <p><strong>Definition:</strong> People from Western countries, especially Europe and North America.</p>
                    <p><strong>Usage:</strong> Used to refer to people from Western cultural backgrounds.</p>
                    <p class="example"><strong>Example:</strong> "Many westerners visit Asia to experience different cultures and traditions."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>spices</h3>
                    <p><strong>Definition:</strong> Aromatic or pungent vegetable substances used to flavor food.</p>
                    <p><strong>Usage:</strong> Refers to seasonings like pepper, cinnamon, cumin, etc.</p>
                    <p class="example"><strong>Example:</strong> "Indian cuisine is famous for its rich use of spices like turmeric and cumin."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>wraps</h3>
                    <p><strong>Definition:</strong> A type of sandwich in which a soft flatbread is rolled around a filling.</p>
                    <p><strong>Usage:</strong> Popular food item often containing vegetables, meat, or other fillings.</p>
                    <p class="example"><strong>Example:</strong> "For lunch, I had a chicken Caesar wrap with fresh vegetables."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>looking forward</h3>
                    <p><strong>Definition:</strong> Feeling excited and happy about something that is going to happen.</p>
                    <p><strong>Usage:</strong> Expresses anticipation for future events.</p>
                    <p class="example"><strong>Example:</strong> "I'm really looking forward to our vacation next month."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>swamp</h3>
                    <p><strong>Definition:</strong> An area of low-lying, uncultivated ground where water collects; a bog or marsh.</p>
                    <p><strong>Usage:</strong> Describes wetland areas with specific ecological characteristics.</p>
                    <p class="example"><strong>Example:</strong> "The mosquitoes were terrible near the swamp after the heavy rains."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>west</h3>
                    <p><strong>Definition:</strong> The direction toward the point of the horizon where the sun sets.</p>
                    <p><strong>Usage:</strong> Can refer to cardinal direction or Western regions/countries.</p>
                    <p class="example"><strong>Example:</strong> "If you travel west from here, you'll eventually reach the coast."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>nearby</h3>
                    <p><strong>Definition:</strong> Not far away; close at hand.</p>
                    <p><strong>Usage:</strong> Describes proximity to a location.</p>
                    <p class="example"><strong>Example:</strong> "There's a good restaurant nearby if you're hungry."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>stabbed</h3>
                    <p><strong>Definition:</strong> Thrust a knife or other pointed weapon into someone or something.</p>
                    <p><strong>Usage:</strong> Describes a specific type of violent action.</p>
                    <p class="example"><strong>Example:</strong> "The victim was stabbed during the robbery attempt."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>quite</h3>
                    <p><strong>Definition:</strong> To a certain or fairly significant extent or degree; fairly.</p>
                    <p><strong>Usage:</strong> Used as an adverb to modify adjectives or other adverbs.</p>
                    <p class="example"><strong>Example:</strong> "The movie was quite interesting, though a bit long."</p>
                </div>
            </div>
        </div>

        <!-- Fill in the Gaps Section -->
        <div id="fill-gaps" class="game-section">
            <div class="word-bank">
                <h3><i class="fas fa-list-ul icon"></i> Word Bank - Choose from these words:</h3>
                <div class="word-options">
                    <span class="word-option">westerners</span>
                    <span class="word-option">spices</span>
                    <span class="word-option">wraps</span>
                    <span class="word-option">looking forward</span>
                    <span class="word-option">swamp</span>
                    <span class="word-option">west</span>
                    <span class="word-option">nearby</span>
                    <span class="word-option">stabbed</span>
                    <span class="word-option">quite</span>
                </div>
            </div>

            <div id="fill-gaps-container">
                <!-- Sentences will be dynamically inserted here -->
            </div>

            <button class="check-btn" onclick="checkFillBlanks()">Check Answers</button>
            <button class="reset-btn" onclick="resetFillBlanks()">Reset Answers</button>
        </div>

        <!-- Matching Section -->
        <div id="matching" class="game-section">
            <h2 style="text-align: center; margin-bottom: 20px; color: #4a6fa5;">Match the words with their definitions</h2>
            <div class="matching-container">
                <div class="match-column">
                    <h4>Vocabulary Words</h4>
                    <div class="match-item" data-word="westerners" onclick="selectMatch(this)">westerners</div>
                    <div class="match-item" data-word="spices" onclick="selectMatch(this)">spices</div>
                    <div class="match-item" data-word="wraps" onclick="selectMatch(this)">wraps</div>
                    <div class="match-item" data-word="looking forward" onclick="selectMatch(this)">looking forward</div>
                    <div class="match-item" data-word="swamp" onclick="selectMatch(this)">swamp</div>
                    <div class="match-item" data-word="west" onclick="selectMatch(this)">west</div>
                    <div class="match-item" data-word="nearby" onclick="selectMatch(this)">nearby</div>
                    <div class="match-item" data-word="stabbed" onclick="selectMatch(this)">stabbed</div>
                    <div class="match-item" data-word="quite" onclick="selectMatch(this)">quite</div>
                </div>
                <div class="match-column">
                    <h4>Definitions</h4>
                    <div id="meanings-container">
                        <!-- Meanings will be dynamically inserted here -->
                    </div>
                </div>
            </div>
            <div class="feedback" id="matching-feedback" style="display: none;"></div>
            <button class="check-btn" onclick="checkMatching()">Check Matching</button>
            <button class="reset-btn" onclick="resetMatching()">Reset Matching</button>
        </div>

        <!-- Multiple Choice Section -->
        <div id="multiple-choice" class="game-section">
            <div class="question">
                <h3>Question 1: Who are "westerners"?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">People from Eastern countries</div>
                    <div class="option" onclick="selectOption(this, true)">People from Western countries</div>
                    <div class="option" onclick="selectOption(this, false)">People who live in the mountains</div>
                    <div class="option" onclick="selectOption(this, false)">People who work in western movies</div>
                </div>
                <div class="feedback" id="mc-feedback-1" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 2: What are "spices" used for?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Cleaning surfaces</div>
                    <div class="option" onclick="selectOption(this, true)">Flavoring food</div>
                    <div class="option" onclick="selectOption(this, false)">Building materials</div>
                    <div class="option" onclick="selectOption(this, false)">Medical treatments only</div>
                </div>
                <div class="feedback" id="mc-feedback-2" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 3: What are "wraps" in food context?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">A type of dessert</div>
                    <div class="option" onclick="selectOption(this, true)">Flatbread rolled around fillings</div>
                    <div class="option" onclick="selectOption(this, false)">A cooking technique</div>
                    <div class="option" onclick="selectOption(this, false)">A type of drink</div>
                </div>
                <div class="feedback" id="mc-feedback-3" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 4: What does "looking forward" express?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Regret about the past</div>
                    <div class="option" onclick="selectOption(this, true)">Excitement about the future</div>
                    <div class="option" onclick="selectOption(this, false)">Confusion about the present</div>
                    <div class="option" onclick="selectOption(this, false)">Fear of something</div>
                </div>
                <div class="feedback" id="mc-feedback-4" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 5: What is a "swamp"?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">A dry desert area</div>
                    <div class="option" onclick="selectOption(this, true)">A wetland area with collected water</div>
                    <div class="option" onclick="selectOption(this, false)">A mountainous region</div>
                    <div class="option" onclick="selectOption(this, false)">A coastal beach</div>
                </div>
                <div class="feedback" id="mc-feedback-5" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 6: What does "west" refer to?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">The direction of sunrise</div>
                    <div class="option" onclick="selectOption(this, true)">The direction of sunset</div>
                    <div class="option" onclick="selectOption(this, false)">The direction of the North Pole</div>
                    <div class="option" onclick="selectOption(this, false)">A type of wind</div>
                </div>
                <div class="feedback" id="mc-feedback-6" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 7: What does "nearby" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Very far away</div>
                    <div class="option" onclick="selectOption(this, true)">Close at hand</div>
                    <div class="option" onclick="selectOption(this, false)">In another country</div>
                    <div class="option" onclick="selectOption(this, false)">Underground</div>
                </div>
                <div class="feedback" id="mc-feedback-7" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 8: What does "stabbed" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Gently touched</div>
                    <div class="option" onclick="selectOption(this, true)">Pierced with a pointed weapon</div>
                    <div class="option" onclick="selectOption(this, false)">Hugged warmly</div>
                    <div class="option" onclick="selectOption(this, false)">Spoke to someone</div>
                </div>
                <div class="feedback" id="mc-feedback-8" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 9: What does "quite" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Not at all</div>
                    <div class="option" onclick="selectOption(this, true)">To a significant extent</div>
                    <div class="option" onclick="selectOption(this, false)">Completely</div>
                    <div class="option" onclick="selectOption(this, false)">Rarely</div>
                </div>
                <div class="feedback" id="mc-feedback-9" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 10: Which sentence uses "looking forward" correctly?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">"I'm looking forward to the exam I failed last week."</div>
                    <div class="option" onclick="selectOption(this, true)">"I'm looking forward to seeing my family during the holidays."</div>
                    <div class="option" onclick="selectOption(this, false)">"I'm looking forward at the beautiful scenery."</div>
                    <div class="option" onclick="selectOption(this, false)">"I'm looking forward for my lost keys."</div>
                </div>
                <div class="feedback" id="mc-feedback-10" style="display: none;"></div>
            </div>
            
            <button class="reset-btn" onclick="resetMultipleChoice()">Reset Answers</button>
        </div>
    </div>

    <script>
        let score = 0;
        let selectedWord = null;
        let selectedMeaning = null;
        let matchedPairs = [];
        
        // Track correct answers for each section
        let fillBlanksCorrect = 0;
        let matchingCorrect = 0;
        let multipleChoiceCorrect = 0;
        
        // Definitions for the matching game
        const definitions = [
            { meaning: "westerners", text: "People from Western countries" },
            { meaning: "spices", text: "Aromatic substances used to flavor food" },
            { meaning: "wraps", text: "Flatbread rolled around fillings" },
            { meaning: "looking forward", text: "Feeling excited about future events" },
            { meaning: "swamp", text: "Wetland area with collected water" },
            { meaning: "west", text: "Direction toward the sunset" },
            { meaning: "nearby", text: "Close at hand; not far away" },
            { meaning: "stabbed", text: "Pierced with a pointed weapon" },
            { meaning: "quite", text: "To a significant extent; fairly" }
        ];

        // Sentences for the fill-in-the-blanks game
        const sentences = [
            { text: "Many <input type='text' class='fill-blank' data-answer='westerners' placeholder='answer'> visit Asia to experience different cultures and traditions.", answer: "westerners" },
            { text: "Indian cuisine is famous for its rich use of <input type='text' class='fill-blank' data-answer='spices' placeholder='answer'> like turmeric and cumin.", answer: "spices" },
            { text: "For lunch, I had a chicken Caesar <input type='text' class='fill-blank' data-answer='wrap' placeholder='answer'> with fresh vegetables.", answer: "wrap" },
            { text: "I'm really <input type='text' class='fill-blank' data-answer='looking forward' placeholder='answer'> to our vacation next month.", answer: "looking forward" },
            { text: "The mosquitoes were terrible near the <input type='text' class='fill-blank' data-answer='swamp' placeholder='answer'> after the heavy rains.", answer: "swamp" },
            { text: "If you travel <input type='text' class='fill-blank' data-answer='west' placeholder='answer'> from here, you'll eventually reach the coast.", answer: "west" },
            { text: "There's a good restaurant <input type='text' class='fill-blank' data-answer='nearby' placeholder='answer'> if you're hungry.", answer: "nearby" },
            { text: "The victim was <input type='text' class='fill-blank' data-answer='stabbed' placeholder='answer'> during the robbery attempt.", answer: "stabbed" },
            { text: "The movie was <input type='text' class='fill-blank' data-answer='quite' placeholder='answer'> interesting, though a bit long.", answer: "quite" },
            { text: "<input type='text' class='fill-blank' data-answer='Westerners' placeholder='answer'> often find Asian customs different from their own.", answer: "Westerners" },
            { text: "This recipe calls for several aromatic <input type='text' class='fill-blank' data-answer='spices' placeholder='answer'> to enhance the flavor.", answer: "spices" },
            { text: "Vegetable <input type='text' class='fill-blank' data-answer='wraps' placeholder='answer'> make a healthy and convenient lunch option.", answer: "wraps" }
        ];

        // Function to shuffle array (Fisher-Yates algorithm)
        function shuffleArray(array) {
            for (let i = array.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [array[i], array[j]] = [array[j], array[i]];
            }
            return array;
        }

        // Initialize the fill-in-the-blanks game with shuffled sentences
        function initFillBlanks() {
            const container = document.getElementById('fill-gaps-container');
            container.innerHTML = '';
            
            // Shuffle the sentences
            const shuffledSentences = shuffleArray([...sentences]);
            
            // Create and append the sentence elements
            shuffledSentences.forEach((sentence, index) => {
                const div = document.createElement('div');
                div.className = 'question';
                div.innerHTML = `
                    <h3>Question ${index + 1}:</h3>
                    <p>${sentence.text}</p>
                    <div class="feedback" id="feedback-${index + 1}" style="display: none;"></div>
                `;
                container.appendChild(div);
            });
        }

        // Initialize the matching game with shuffled definitions
        function initMatchingGame() {
            const meaningsContainer = document.getElementById('meanings-container');
            meaningsContainer.innerHTML = '';
            
            // Shuffle the definitions
            const shuffledDefinitions = shuffleArray([...definitions]);
            
            // Create and append the definition elements
            shuffledDefinitions.forEach(def => {
                const div = document.createElement('div');
                div.className = 'match-item';
                div.setAttribute('data-meaning', def.meaning);
                div.onclick = function() { selectMatch(this); };
                div.textContent = def.text;
                meaningsContainer.appendChild(div);
            });
        }

        function showSection(sectionId) {
            // Hide all sections
            document.querySelectorAll('.game-section').forEach(section => {
                section.classList.remove('active');
            });
            
            // Remove active class from all buttons
            document.querySelectorAll('.nav-btn').forEach(btn => {
                btn.classList.remove('active');
            });
            
            // Show selected section
            document.getElementById(sectionId).classList.add('active');
            
            // Add active class to clicked button
            event.target.classList.add('active');
            
            // If showing fill-in-the-blanks section, reinitialize with shuffled sentences
            if (sectionId === 'fill-gaps') {
                initFillBlanks();
            }
            
            // If showing matching section, reinitialize with shuffled definitions
            if (sectionId === 'matching') {
                initMatchingGame();
                // Reset matching game state
                document.querySelectorAll('.match-item').forEach(item => {
                    item.classList.remove('selected', 'matched');
                });
                selectedWord = null;
                selectedMeaning = null;
                matchedPairs = [];
                document.getElementById('matching-feedback').style.display = 'none';
            }
            
            // Update score display
            updateScore();
        }

        function checkFillBlanks() {
            const blanks = document.querySelectorAll('.fill-blank');
            let correctCount = 0;
            
            blanks.forEach((blank, index) => {
                const userAnswer = blank.value.toLowerCase().trim();
                const correctAnswer = blank.dataset.answer.toLowerCase();
                
                if (userAnswer === correctAnswer) {
                    blank.classList.remove('incorrect');
                    blank.classList.add('correct');
                    correctCount++;
                } else {
                    blank.classList.remove('correct');
                    blank.classList.add('incorrect');
                }
                
                // Show feedback for each question
                const feedback = document.getElementById(`feedback-${index+1}`);
                if (userAnswer === correctAnswer) {
                    feedback.textContent = '✅ Correct!';
                    feedback.className = 'feedback correct';
                } else {
                    feedback.textContent = `❌ Incorrect. The correct answer is: "${blank.dataset.answer}"`;
                    feedback.className = 'feedback incorrect';
                }
                feedback.style.display = 'block';
            });
            
            fillBlanksCorrect = correctCount;
            updateScore();
        }

        function resetFillBlanks() {
            const blanks = document.querySelectorAll('.fill-blank');
            blanks.forEach(blank => {
                blank.value = '';
                blank.classList.remove('correct', 'incorrect');
            });
            
            const feedbacks = document.querySelectorAll('#fill-gaps .feedback');
            feedbacks.forEach(feedback => {
                feedback.style.display = 'none';
            });
            
            fillBlanksCorrect = 0;
            updateScore();
        }

        function selectMatch(element) {
            if (element.classList.contains('matched')) return;
            
            if (element.dataset.word) {
                // Word selected
                if (selectedWord) selectedWord.classList.remove('selected');
                selectedWord = element;
                element.classList.add('selected');
            } else {
                // Meaning selected
                if (selectedMeaning) selectedMeaning.classList.remove('selected');
                selectedMeaning = element;
                element.classList.add('selected');
            }
            
            // Check if we have both word and meaning selected
            if (selectedWord && selectedMeaning) {
                checkMatch();
            }
        }

        function checkMatch() {
            const feedback = document.getElementById('matching-feedback');
            
            if (selectedWord.dataset.word === selectedMeaning.dataset.meaning) {
                // Correct match
                selectedWord.classList.remove('selected');
                selectedWord.classList.add('matched');
                selectedMeaning.classList.remove('selected');
                selectedMeaning.classList.add('matched');
                
                matchedPairs.push(selectedWord.dataset.word);
                
                feedback.textContent = '✅ Correct match!';
                feedback.className = 'feedback correct';
                
                // Check if all matches are complete
                if (matchedPairs.length === definitions.length) {
                    feedback.textContent = '🎉 Congratulations! You matched all terms correctly!';
                }
            } else {
                // Incorrect match
                feedback.textContent = '❌ Incorrect match. Try again.';
                feedback.className = 'feedback incorrect';
            }
            
            feedback.style.display = 'block';
            selectedWord = null;
            selectedMeaning = null;
            
            matchingCorrect = matchedPairs.length;
            updateScore();
        }

        function checkMatching() {
            const allMatches = document.querySelectorAll('.match-item[data-word]');
            let allCorrect = true;
            
            allMatches.forEach(item => {
                if (!item.classList.contains('matched')) {
                    allCorrect = false;
                }
            });
            
            const feedback = document.getElementById('matching-feedback');
            if (allCorrect) {
                feedback.textContent = '🎉 Excellent! All matches are correct!';
                feedback.className = 'feedback correct';
            } else {
                const unmatchedCount = definitions.length - matchedPairs.length;
                feedback.textContent = `You have ${unmatchedCount} unmatched pair${unmatchedCount !== 1 ? 's' : ''}. Keep trying!`;
                feedback.className = 'feedback incorrect';
            }
            feedback.style.display = 'block';
        }

        function resetMatching() {
            document.querySelectorAll('.match-item').forEach(item => {
                item.classList.remove('selected', 'matched');
            });
            
            initMatchingGame();
            
            selectedWord = null;
            selectedMeaning = null;
            matchedPairs = [];
            
            document.getElementById('matching-feedback').style.display = 'none';
            
            matchingCorrect = 0;
            updateScore();
        }

        function selectOption(element, isCorrect) {
            // Remove selection from all options in this question
            const options = element.parentElement.querySelectorAll('.option');
            options.forEach(opt => {
                opt.classList.remove('selected');
                opt.classList.remove('correct');
                opt.classList.remove('incorrect');
            });
            
            // Mark the selected option
            element.classList.add('selected');
            
            const questionNumber = element.closest('.question').querySelector('h3').textContent.match(/\d+/)[0];
            const feedback = document.getElementById(`mc-feedback-${questionNumber}`);
            
            if (isCorrect) {
                element.classList.add('correct');
                feedback.textContent = '✅ Correct!';
                feedback.className = 'feedback correct';
            } else {
                element.classList.add('incorrect');
                feedback.textContent = '❌ Incorrect. Try again.';
                feedback.className = 'feedback incorrect';
                
                // Show the correct answer
                options.forEach(opt => {
                    if (opt.onclick.toString().includes('true')) {
                        opt.classList.add('correct');
                    }
                });
            }
            
            feedback.style.display = 'block';
            
            // Count correct answers in multiple choice
            multipleChoiceCorrect = document.querySelectorAll('#multiple-choice .option.correct.selected').length;
            updateScore();
        }

        function resetMultipleChoice() {
            document.querySelectorAll('#multiple-choice .option').forEach(option => {
                option.classList.remove('selected', 'correct', 'incorrect');
            });
            
            document.querySelectorAll('#multiple-choice .feedback').forEach(feedback => {
                feedback.style.display = 'none';
            });
            
            multipleChoiceCorrect = 0;
            updateScore();
        }

        function updateScore() {
            // Total score
            score = fillBlanksCorrect + matchingCorrect + multipleChoiceCorrect;
            document.getElementById('score').textContent = score;
        }
        
        // Initialize the page
        window.onload = function() {
            initFillBlanks();
            initMatchingGame();
        }
    </script>
</body>
</html>
