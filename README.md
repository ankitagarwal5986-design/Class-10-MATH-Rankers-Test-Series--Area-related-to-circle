<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Areas Related to Circles - Online Test (RTS-11)</title>
    <style>
        :root {
            --primary: #1a73e8;
            --success: #28a745;
            --danger: #dc3545;
            --bg: #f8f9fa;
            --card-bg: #ffffff;
            --text: #202124;
            --border: #dadce0;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg);
            color: var(--text);
            line-height: 1.6;
            margin: 0;
            padding: 20px;
        }

        .container {
            max-width: 900px;
            margin: 0 auto;
            background: var(--card-bg);
            padding: 30px;
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
        }

        .header {
            text-align: center;
            border-bottom: 2px solid var(--border);
            padding-bottom: 20px;
            margin-bottom: 30px;
        }

        .header h1 { margin: 0; color: var(--primary); font-size: 24px; }
        .header h2 { margin: 5px 0 0 0; font-size: 18px; color: #5f6368; }
        .meta-info {
            display: flex;
            justify-content: space-between;
            margin-top: 15px;
            font-weight: bold;
            background: #e8f0fe;
            padding: 10px 15px;
            border-radius: 6px;
        }

        .section-header {
            background: var(--primary);
            color: white;
            padding: 8px 15px;
            border-radius: 6px;
            margin-top: 30px;
            font-size: 16px;
        }

        .question-card {
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 20px;
            margin: 20px 0;
            background: #fff;
        }

        .question-title {
            font-weight: 600;
            margin-bottom: 12px;
        }

        .mcq-options label {
            display: block;
            padding: 10px 12px;
            margin: 6px 0;
            border: 1px solid var(--border);
            border-radius: 6px;
            cursor: pointer;
            transition: background 0.2s;
        }

        .mcq-options label:hover { background: #f1f3f4; }
        .mcq-options input[type="radio"] { margin-right: 10px; }

        .blank-step {
            margin: 12px 0;
            display: flex;
            align-items: center;
            flex-wrap: wrap;
            gap: 8px;
        }

        .blank-input {
            width: 140px;
            padding: 6px 10px;
            border: 1px solid #767676;
            border-radius: 4px;
            font-size: 14px;
        }

        .blank-input:disabled {
            background-color: #e9ecef;
            color: #495057;
        }

        .submit-container {
            text-align: center;
            margin-top: 40px;
        }

        .btn-submit {
            background: var(--primary);
            color: white;
            border: none;
            padding: 14px 40px;
            font-size: 18px;
            font-weight: bold;
            border-radius: 8px;
            cursor: pointer;
            transition: background 0.2s;
        }

        .btn-submit:hover { background: #1557b0; }

        #result-board {
            display: none;
            background: #e6f4ea;
            border: 2px solid var(--success);
            border-radius: 8px;
            padding: 20px;
            text-align: center;
            margin-bottom: 30px;
        }

        #result-board h2 { color: var(--success); margin-top: 0; }

        .correct-answer-text {
            display: none;
            margin-top: 10px;
            padding: 10px;
            background: #f8d7da;
            border-left: 4px solid var(--danger);
            color: #721c24;
            font-size: 14px;
            border-radius: 4px;
        }

        .correct-answer-text.show { display: block; }
        .is-correct { border-color: var(--success) !important; background-color: #e6f4ea !important; }
        .is-wrong { border-color: var(--danger) !important; background-color: #f8d7da !important; }
    </style>
</head>
<body>

<div class="container">
    <div class="header">
        <h1>RANKERS TEST SERIES (RTS-11)</h1>
        <h2>TOPIC: AREAS RELATED TO CIRCLES</h2>
        <div class="meta-info">
            <span>Subject: Mathematics (Class 10)</span>
            <span>Max Marks: 40</span>
            <span>Time: 90 Mins</span>
        </div>
    </div>

    <!-- Results Overview -->
    <div id="result-board">
        <h2>Test Completed!</h2>
        <p style="font-size: 20px; margin: 5px 0;">Your Score: <b id="score-val">0</b> / 40</p>
        <p>Review your answers below. Correct answers and step-by-step solutions are now visible.</p>
    </div>

    <form id="test-form">
        <!-- SECTION A -->
        <div class="section-header">SECTION A — MCQs & Assertion-Reason (1 Mark Each)</div>

        <!-- Q1 -->
        <div class="question-card" id="card-q1">
            <div class="question-title">Q01. The ratio of the areas of two circles is 9 : 16. The ratio of their circumferences will be:</div>
            <div class="mcq-options">
                <label><input type="radio" name="q1" value="A"> (A) 3 : 4</label>
                <label><input type="radio" name="q1" value="B"> (B) 9 : 16</label>
                <label><input type="radio" name="q1" value="C"> (C) 81 : 256</label>
                <label><input type="radio" name="q1" value="D"> (D) 4 : 3</label>
            </div>
            <div class="correct-answer-text" id="ans-q1">Correct Answer: <b>(A) 3 : 4</b><br><i>Explanation: Area ratio = r1² : r2² = 9 : 16 ⇒ r1 : r2 = 3 : 4. Circumference ratio = 2πr1 : 2πr2 = 3 : 4.</i></div>
        </div>

        <!-- Q2 -->
        <div class="question-card" id="card-q2">
            <div class="question-title">Q02. The area of a sector of a circle of radius r is (π r²)/4. The angle of the sector is:</div>
            <div class="mcq-options">
                <label><input type="radio" name="q2" value="A"> (A) 60°</label>
                <label><input type="radio" name="q2" value="B"> (B) 90°</label>
                <label><input type="radio" name="q2" value="C"> (C) 120°</label>
                <label><input type="radio" name="q2" value="D"> (D) 180°</label>
            </div>
            <div class="correct-answer-text" id="ans-q2">Correct Answer: <b>(B) 90°</b><br><i>Explanation: (θ/360°) × π r² = (1/4) π r² ⇒ θ/360° = 1/4 ⇒ θ = 90°.</i></div>
        </div>

        <!-- Q3 -->
        <div class="question-card" id="card-q3">
            <div class="question-title">Q03. If the perimeter of a semicircular protractor is 72 cm, then its diameter is: [Use π = 22/7]</div>
            <div class="mcq-options">
                <label><input type="radio" name="q3" value="A"> (A) 18 cm</label>
                <label><input type="radio" name="q3" value="B"> (B) 24 cm</label>
                <label><input type="radio" name="q3" value="C"> (C) 28 cm</label>
                <label><input type="radio" name="q3" value="D"> (D) 48 cm</label>
            </div>
            <div class="correct-answer-text" id="ans-q3">Correct Answer: <b>(C) 28 cm</b><br><i>Explanation: Perimeter = π r + 2r = r(22/7 + 2) = r(36/7) = 72 ⇒ r = 14 cm ⇒ Diameter = 28 cm.</i></div>
        </div>

        <!-- Q4 -->
        <div class="question-card" id="card-q4">
            <div class="question-title">Q04. The difference between the circumference and the diameter of a circle is 30 cm. The radius of the circle is:</div>
            <div class="mcq-options">
                <label><input type="radio" name="q4" value="A"> (A) 14 cm</label>
                <label><input type="radio" name="q4" value="B"> (B) 7 cm</label>
                <label><input type="radio" name="q4" value="C"> (C) 21 cm</label>
                <label><input type="radio" name="q4" value="D"> (D) 28 cm</label>
            </div>
            <div class="correct-answer-text" id="ans-q4">Correct Answer: <b>(B) 7 cm</b><br><i>Explanation: 2πr - 2r = 30 ⇒ 2r(22/7 - 1) = 30 ⇒ 2r(15/7) = 30 ⇒ r = 7 cm.</i></div>
        </div>

        <!-- Q5 -->
        <div class="question-card" id="card-q5">
            <div class="question-title">Q05. A horse is tied to a peg at one corner of a square-shaped grass field of side 15 m by a rope 5 m long. The area of the field in which the horse can graze is:</div>
            <div class="mcq-options">
                <label><input type="radio" name="q5" value="A"> (A) 25π / 4 m²</label>
                <label><input type="radio" name="q5" value="B"> (B) 75π m²</label>
                <label><input type="radio" name="q5" value="C"> (C) 100π m²</label>
                <label><input type="radio" name="q5" value="D"> (D) 225π m²</label>
            </div>
            <div class="correct-answer-text" id="ans-q5">Correct Answer: <b>(A) 25π / 4 m²</b><br><i>Explanation: Grazing area = Area of quadrant = (1/4) π r² = (1/4) π (5)² = 25π / 4 m².</i></div>
        </div>

        <!-- Q6 -->
        <div class="question-card" id="card-q6">
            <div class="question-title">Q06. A chord of a circle of radius 10 cm subtends a right angle at the center. The area (in cm²) of the minor segment is:</div>
            <div class="mcq-options">
                <label><input type="radio" name="q6" value="A"> (A) 25π - 50</label>
                <label><input type="radio" name="q6" value="B"> (B) 50π - 100</label>
                <label><input type="radio" name="q6" value="C"> (C) 75π - 50</label>
                <label><input type="radio" name="q6" value="D"> (D) 100π - 100</label>
            </div>
            <div class="correct-answer-text" id="ans-q6">Correct Answer: <b>(A) 25π - 50</b><br><i>Explanation: Area of minor segment = Area of sector (90°) - Area of Δ = (90/360) π (10)² - (1/2)(10)(10) = 25π - 50.</i></div>
        </div>

        <!-- Q7 -->
        <div class="question-card" id="card-q7">
            <div class="question-title">Q07. The wheel of a car makes 1000 revolutions. If the diameter of the wheel is 84 cm, the distance covered is:</div>
            <div class="mcq-options">
                <label><input type="radio" name="q7" value="A"> (A) 2.64 km</label>
                <label><input type="radio" name="q7" value="B"> (B) 2.44 km</label>
                <label><input type="radio" name="q7" value="C"> (C) 2.64 m</label>
                <label><input type="radio" name="q7" value="D"> (D) 2.64 cm</label>
            </div>
            <div class="correct-answer-text" id="ans-q7">Correct Answer: <b>(A) 2.64 km</b><br><i>Explanation: Distance = 1000 × Circumference = 1000 × (22/7) × 0.84 m = 2640 m = 2.64 km.</i></div>
        </div>

        <!-- Q8 -->
        <div class="question-card" id="card-q8">
            <div class="question-title">Q08. The radii of two concentric circles are 13 cm and 8 cm. The area of the ring (shaded region) between them is:</div>
            <div class="mcq-options">
                <label><input type="radio" name="q8" value="A"> (A) 69π cm²</label>
                <label><input type="radio" name="q8" value="B"> (B) 105π cm²</label>
                <label><input type="radio" name="q8" value="C"> (C) 169π cm²</label>
                <label><input type="radio" name="q8" value="D"> (D) 225π cm²</label>
            </div>
            <div class="correct-answer-text" id="ans-q8">Correct Answer: <b>(B) 105π cm²</b><br><i>Explanation: Ring area = π(R² - r²) = π(13² - 8²) = π(169 - 64) = 105π cm².</i></div>
        </div>

        <!-- Q9 -->
        <div class="question-card" id="card-q9">
            <div class="question-title">Q09. Assertion (A): The diameter of a wheel is 1.4 m. To cover 1.1 km, the wheel shall make 250 revolutions.<br>Reason (R): Circumference of a circle = π (d/2) where d is the diameter.</div>
            <div class="mcq-options">
                <label><input type="radio" name="q9" value="A"> (A) Both A and R are true and R is correct explanation of A.</label>
                <label><input type="radio" name="q9" value="B"> (B) Both A and R are true but R is NOT correct explanation of A.</label>
                <label><input type="radio" name="q9" value="C"> (C) A is true but R is false.</label>
                <label><input type="radio" name="q9" value="D"> (D) A is false but R is true.</label>
            </div>
            <div class="correct-answer-text" id="ans-q9">Correct Answer: <b>(C) A is true but R is false.</b><br><i>Explanation: Circumference = π × d = (22/7) × 1.4 = 4.4 m. Revolutions = 1100 / 4.4 = 250 (A is True). Reason R states Circumference = π(d/2), which is incorrect since Circumference = π d (R is False).</i></div>
        </div>

        <!-- Q10 -->
        <div class="question-card" id="card-q10">
            <div class="question-title">Q10. Assertion (A): A circular park has a path running around it of width 7 m. If outer radius is 21 m, area of path is 770 m².<br>Reason (R): Area of a segment = Area of sector - Area of triangle.</div>
            <div class="mcq-options">
                <label><input type="radio" name="q10" value="A"> (A) Both A and R are true and R is correct explanation of A.</label>
                <label><input type="radio" name="q10" value="B"> (B) Both A and R are true but R is NOT correct explanation of A.</label>
                <label><input type="radio" name="q10" value="C"> (C) A is true but R is false.</label>
                <label><input type="radio" name="q10" value="D"> (D) A is false but R is true.</label>
            </div>
            <div class="correct-answer-text" id="ans-q10">Correct Answer: <b>(B) Both A and R are true but R is NOT correct explanation of A.</b><br><i>Explanation: Outer radius R = 21, inner radius r = 14. Path area = (22/7)(21² - 14²) = (22/7)(35)(7) = 770 m² (A is True). Reason R correctly states the formula for segment area (R is True), but it does not explain A.</i></div>
        </div>

        <!-- SECTION B -->
        <div class="section-header">SECTION B — Short Answer Subjective (2 Marks Each)</div>

        <!-- Q11 -->
        <div class="question-card" id="card-q11">
            <div class="question-title">Q11. In a circle of radius 21 cm, an arc subtends an angle of 60° at the centre. Find the area of the sector and the length of the arc:</div>
            <div class="blank-step">Step 1: Length of arc = (60/360) × 2 × (22/7) × 21 = <input type="text" class="blank-input" data-ans="22" id="q11-b1"> cm.</div>
            <div class="blank-step">Step 2: Area of sector = (60/360) × (22/7) × 21 × 21 = <input type="text" class="blank-input" data-ans="231" id="q11-b2"> cm².</div>
            <div class="correct-answer-text" id="ans-q11">Answers: 1: <b>22</b> | 2: <b>231</b></div>
        </div>

        <!-- Q12 -->
        <div class="question-card" id="card-q12">
            <div class="question-title">Q12. (a) Square field side 15 m, horse tied by 5 m rope. Find grazing area and increase if rope becomes 10 m (π = 3.14) OR (b) Concentric circles radii 2 cm and 5 cm, sector angle 60°. Find shaded region area:</div>
            <div class="blank-step">Part (a): Initial grazing area = (1/4) × 3.14 × 5² = <input type="text" class="blank-input" data-ans="19.625" id="q12-b1"> m².</div>
            <div class="blank-step">Step 2: Area with 10 m rope = (1/4) × 3.14 × 10² = 78.5 m².</div>
            <div class="blank-step">Step 3: Increase in grazing area = 78.5 - 19.625 = <input type="text" class="blank-input" data-ans="58.875" id="q12-b2"> m².</div>
            <div class="blank-step">Part (b): Shaded region area = (60/360) × π × (5² - 2²) = (1/6) × (22/7) × 21 = <input type="text" class="blank-input" data-ans="11" id="q12-b3"> cm².</div>
            <div class="correct-answer-text" id="ans-q12">Answers: 1: <b>19.625</b> | 2: <b>58.875</b> | 3: <b>11</b></div>
        </div>

        <!-- SECTION C -->
        <div class="section-header">SECTION C — Short Answer Subjective (3 Marks Each)</div>

        <!-- Q13 -->
        <div class="question-card" id="card-q13">
            <div class="question-title">Q13. (a) Sector of radius 7 cm and central angle 90°. Find sector area and major sector area OR (b) Semi-circles on PQ, QR, RS with PQ=QR=RS=4 cm. Find shaded region area:</div>
            <div class="blank-step">Part (a): Minor sector area = (90/360) × (22/7) × 7² = <input type="text" class="blank-input" data-ans="38.5" id="q13-b1"> cm².</div>
            <div class="blank-step">Step 2: Major sector area = Total Circle Area - 38.5 = 154 - 38.5 = <input type="text" class="blank-input" data-ans="115.5" id="q13-b2"> cm².</div>
            <div class="blank-step">Part (b): Shaded Area = S1 (d=12) - S2 (d=8) + S3 (d=4) = (1/2)π(6² - 4² + 2²) = (1/2) × (22/7) × 24 = <input type="text" class="blank-input" data-ans="37.71" id="q13-b3"> cm² (or 12π).</div>
            <div class="correct-answer-text" id="ans-q13">Answers: 1: <b>38.5</b> | 2: <b>115.5</b> | 3: <b>37.71</b></div>
        </div>

        <!-- Q14 -->
        <div class="question-card" id="card-q14">
            <div class="question-title">Q14. A chord of radius 14 cm subtends 60° at centre. Find area of minor segment and major segment:</div>
            <div class="blank-step">1. Sector Area = (60/360) × (22/7) × 14² = <input type="text" class="blank-input" data-ans="102.67" id="q14-b1"> cm².</div>
            <div class="blank-step">2. Triangle Area = (√3/4) × 14² = 49√3 ≈ <input type="text" class="blank-input" data-ans="84.87" id="q14-b2"> cm².</div>
            <div class="blank-step">3. Minor Segment Area = 102.67 - 84.87 = <input type="text" class="blank-input" data-ans="17.8" id="q14-b3"> cm².</div>
            <div class="blank-step">4. Major Segment Area = Total Area (616) - Minor Segment = <input type="text" class="blank-input" data-ans="598.2" id="q14-b4"> cm².</div>
            <div class="correct-answer-text" id="ans-q14">Answers: 1: <b>102.67</b> | 2: <b>84.87</b> | 3: <b>17.8</b> | 4: <b>598.2</b></div>
        </div>

        <!-- Q15 -->
        <div class="question-card" id="card-q15">
            <div class="question-title">Q15. Two circles touch externally, sum of areas is 52π cm², distance between centres is 10 cm. Find radii:</div>
            <div class="blank-step">1. Given r1 + r2 = <input type="text" class="blank-input" data-ans="10" id="q15-b1"> cm.</div>
            <div class="blank-step">2. Area equation: π r1² + π r2² = 52π ⇒ r1² + r2² = <input type="text" class="blank-input" data-ans="52" id="q15-b2">.</div>
            <div class="blank-step">3. Substitute r2 = 10 - r1: r1² + (10 - r1)² = 52 ⇒ 2r1² - 20r1 + 48 = 0 ⇒ r1² - 10r1 + 24 = 0.</div>
            <div class="blank-step">4. Radii are <input type="text" class="blank-input" data-ans="6" id="q15-b3"> cm and <input type="text" class="blank-input" data-ans="4" id="q15-b4"> cm.</div>
            <div class="correct-answer-text" id="ans-q15">Answers: 1: <b>10</b> | 2: <b>52</b> | 3: <b>6</b> | 4: <b>4</b></div>
        </div>

        <!-- Q16 -->
        <div class="question-card" id="card-q16">
            <div class="question-title">Q16. Side of square is 28 cm. Radius of each circle is 14 cm with centers at O and O1. Find shaded area:</div>
            <div class="blank-step">1. Area of Square = 28 × 28 = <input type="text" class="blank-input" data-ans="784" id="q16-b1"> cm².</div>
            <div class="blank-step">2. Total area of two full circles = 2 × (22/7) × 14² = <input type="text" class="blank-input" data-ans="1232" id="q16-b2"> cm².</div>
            <div class="blank-step">3. Area of two overlapping quadrants inside square = 2 × (1/4) × (22/7) × 14² = 308 cm².</div>
            <div class="blank-step">4. Shaded Region = Area of Square + 2 × (3/4 Circle Area) = 784 + 2 × 462 = <input type="text" class="blank-input" data-ans="1708" id="q16-b3"> cm².</div>
            <div class="correct-answer-text" id="ans-q16">Answers: 1: <b>784</b> | 2: <b>1232</b> | 3: <b>1708</b></div>
        </div>

        <!-- SECTION D -->
        <div class="section-header">SECTION D — Long Answer Subjective (5 Marks Each)</div>

        <!-- Q17 -->
        <div class="question-card" id="card-q17">
            <div class="question-title">Q17. (a) Square ABCD side 12 cm with 4 flower petals/semicircles (π = 3.14). Find shaded design area OR (b) Square OABC side 20 cm in quadrant OPBQ. Find shaded area:</div>
            <div class="blank-step">Part (a): Area of 4 unshaded regions = 2 × (Square Area - 2 Semicircles) = 2 × (144 - 3.14 × 6²) = <input type="text" class="blank-input" data-ans="61.92" id="q17-b1"> cm².</div>
            <div class="blank-step">Step 2: Shaded Design Area = Square Area - Unshaded Area = 144 - 61.92 = <input type="text" class="blank-input" data-ans="82.08" id="q17-b2"> cm².</div>
            <div class="blank-step">Part (b): Radius of quadrant = OB = √(20² + 20²) = 20√2 cm.</div>
            <div class="blank-step">Step 4: Quadrant Area = (1/4) × 3.14 × (20√2)² = (1/4) × 3.14 × 800 = <input type="text" class="blank-input" data-ans="628" id="q17-b3"> cm².</div>
            <div class="blank-step">Step 5: Shaded Area = Quadrant Area - Square Area (400) = <input type="text" class="blank-input" data-ans="228" id="q17-b4"> cm².</div>
            <div class="correct-answer-text" id="ans-q17">Answers: 1: <b>61.92</b> | 2: <b>82.08</b> | 3: <b>628</b> | 4: <b>228</b></div>
        </div>

        <!-- Q18 -->
        <div class="question-card" id="card-q18">
            <div class="question-title">Q18. Athletic track 14 m wide has 2 straight sections 120 m long and semicircular ends with inner radius 35 m. Calculate track area:</div>
            <div class="blank-step">1. Area of 2 straight rectangular tracks = 2 × (120 × 14) = <input type="text" class="blank-input" data-ans="3360" id="q18-b1"> m².</div>
            <div class="blank-step">2. Inner radius r = 35 m, Outer radius R = 35 + 14 = <input type="text" class="blank-input" data-ans="49" id="q18-b2"> m.</div>
            <div class="blank-step">3. Area of 2 semicircular ends (forming one ring) = π(R² - r²) = (22/7)(49² - 35²) = (22/7)(84)(14) = <input type="text" class="blank-input" data-ans="3696" id="q18-b3"> m².</div>
            <div class="blank-step">4. Total Area of Track = 3360 + 3696 = <input type="text" class="blank-input" data-ans="7056" id="q18-b4"> m².</div>
            <div class="correct-answer-text" id="ans-q18">Answers: 1: <b>3360</b> | 2: <b>49</b> | 3: <b>3696</b> | 4: <b>7056</b></div>
        </div>

        <!-- SECTION E -->
        <div class="section-header">SECTION E — Case-Study Based Question (4 Marks)</div>

        <!-- Q19 -->
        <div class="question-card" id="card-q19">
            <div class="question-title">Q19. Circular park radius r = 21 m with concrete path of width 3.5 m around it. Use π = 22/7.</div>
            <div class="blank-step">
                (i) Area of grassy part = π r² = (22/7) × 21 × 21 = <input type="text" class="blank-input" data-ans="1386" id="q19-b1"> m².
            </div>
            <div class="blank-step">
                (ii) Outer radius R = 21 + 3.5 = 24.5 m. Area of concrete path = π(R² - r²) = (22/7)(24.5² - 21²) = (22/7)(45.5)(3.5) = <input type="text" class="blank-input" data-ans="500.5" id="q19-b2"> m².
            </div>
            <div class="blank-step">
                (iii-a) Total tiling cost @ ₹120/m² = 500.5 × 120 = ₹<input type="text" class="blank-input" data-ans="60060" id="q19-b3">.
            </div>
            <div class="blank-step">
                (iii-b) Fountain area = (22/7) × 3.5² = 38.5 m². Remaining grass area = 1386 - 38.5 = <input type="text" class="blank-input" data-ans="1347.5" id="q19-b4"> m².
            </div>
            <div class="correct-answer-text" id="ans-q19">Answers: (i): <b>1386</b> | (ii): <b>500.5</b> | (iii-a): <b>60060</b> | (iii-b): <b>1347.5</b></div>
        </div>

        <div class="submit-container">
            <button type="button" class="btn-submit" onclick="submitTest()">FINAL SUBMIT TEST</button>
        </div>
    </form>
</div>

<script>
    const mcqAnswers = {
        q1: 'A',
        q2: 'B',
        q3: 'C',
        q4: 'B',
        q5: 'A',
        q6: 'A',
        q7: 'A',
        q8: 'B',
        q9: 'C',
        q10: 'B'
    };

    function submitTest() {
        if (!confirm("Are you sure you want to finalize and submit your test?")) {
            return;
        }

        let totalScore = 0;

        // Grade MCQs (10 Marks)
        for (let i = 1; i <= 10; i++) {
            const card = document.getElementById(`card-q${i}`);
            const selected = document.querySelector(`input[name="q${i}"]:checked`);
            const ansDiv = document.getElementById(`ans-q${i}`);

            if (selected && selected.value === mcqAnswers[`q${i}`]) {
                totalScore += 1;
                card.classList.add('is-correct');
            } else {
                card.classList.add('is-wrong');
            }
            ansDiv.classList.add('show');
        }

        // Helper to check text answer variations (whitespace/case-insensitive)
        const checkAns = (input, expected) => {
            const userVal = input.value.trim().toLowerCase().replace(/\s+/g, '');
            const targetVal = expected.toLowerCase().replace(/\s+/g, '');
            return userVal === targetVal;
        };

        // Grade Subjective Questions (Q11 - Q19)
        const subjectiveQuestions = [
            { id: 'q11', marks: 2, totalBlanks: 2 },
            { id: 'q12', marks: 2, totalBlanks: 3 },
            { id: 'q13', marks: 3, totalBlanks: 3 },
            { id: 'q14', marks: 3, totalBlanks: 4 },
            { id: 'q15', marks: 3, totalBlanks: 4 },
            { id: 'q16', marks: 3, totalBlanks: 3 },
            { id: 'q17', marks: 5, totalBlanks: 4 },
            { id: 'q18', marks: 5, totalBlanks: 4 },
            { id: 'q19', marks: 4, totalBlanks: 4 }
        ];

        subjectiveQuestions.forEach(q => {
            const card = document.getElementById(`card-${q.id}`);
            const ansDiv = document.getElementById(`ans-${q.id}`);
            let correctBlanks = 0;

            for (let b = 1; b <= q.totalBlanks; b++) {
                const input = document.getElementById(`${q.id}-b${b}`);
                if (input) {
                    const isCorrect = checkAns(input, input.dataset.ans);
                    if (isCorrect) {
                        correctBlanks++;
                        input.style.borderColor = "var(--success)";
                        input.style.backgroundColor = "#e6f4ea";
                    } else {
                        input.style.borderColor = "var(--danger)";
                        input.style.backgroundColor = "#f8d7da";
                    }
                }
            }

            // Proportional Marks per question based on correct step blanks
            let qScore = (correctBlanks / q.totalBlanks) * q.marks;
            totalScore += qScore;

            if (correctBlanks === q.totalBlanks) {
                card.classList.add('is-correct');
            } else {
                card.classList.add('is-wrong');
            }

            ansDiv.classList.add('show');
        });

        // Show Score and Disable Editing
        document.getElementById('score-val').innerText = totalScore.toFixed(1);
        document.getElementById('result-board').style.display = 'block';

        // Disable input fields
        const allInputs = document.querySelectorAll('input');
        allInputs.forEach(input => input.disabled = true);
        
        // Hide Submit button
        document.querySelector('.submit-container').style.display = 'none';

        // Scroll to top to view result
        window.scrollTo({ top: 0, behavior: 'smooth' });
    }
</script>
</body>
</html>
