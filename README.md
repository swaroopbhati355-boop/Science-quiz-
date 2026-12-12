# Science-quiz-
Online quiz with timer
<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>कक्षा 10 केमिस्ट्री चैलेंज — 25 कठिन प्रश्न (10s)</title>
  <style>
    * {
      box-sizing: border-box;
    }
    body {
      font-family: system-ui, -apple-system, sans-serif;
      background: #090d16;
      color: #f8fafc;
      margin: 0;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 16px;
    }
    .container {
      background: #111827;
      border: 1px solid #334155;
      border-radius: 16px;
      padding: 24px;
      max-width: 680px;
      width: 100%;
      box-shadow: 0 20px 45px rgba(0, 0, 0, 0.5);
    }
    .top-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      margin-bottom: 18px;
      padding-bottom: 12px;
      border-bottom: 1px solid #1e293b;
    }
    .q-counter {
      font-size: 0.95rem;
      font-weight: 700;
      color: #cbd5e1;
    }
    .timer {
      font-size: 1.45rem;
      font-weight: 800;
      color: #38bdf8;
      background: #090d16;
      padding: 6px 14px;
      border-radius: 10px;
      border: 1px solid #334155;
      font-variant-numeric: tabular-nums;
    }
    .timer.urgent {
      color: #f87171;
      border-color: #f87171;
    }
    .question {
      font-size: 1.12rem;
      line-height: 1.58;
      font-weight: 600;
      margin-bottom: 20px;
      color: #f8fafc;
    }
    .options {
      display: flex;
      flex-direction: column;
      gap: 11px;
    }
    .option-btn {
      width: 100%;
      text-align: left;
      background: #090d16;
      color: #f8fafc;
      border: 1px solid #334155;
      border-radius: 12px;
      padding: 13px 16px;
      font-size: 0.98rem;
      line-height: 1.45;
      cursor: pointer;
      transition: background 0.15s ease, border-color 0.15s ease;
    }
    .option-btn:hover {
      background: #172554;
      border-color: #38bdf8;
    }
    .result-box {
      text-align: center;
      padding: 12px 4px;
    }
    .rank-badge {
      display: inline-block;
      font-size: 1.15rem;
      font-weight: 800;
      padding: 8px 16px;
      border-radius: 999px;
      background: #1e293b;
      color: #facc15;
      border: 1px solid #facc15;
      margin-top: 8px;
    }
    .score-text {
      font-size: 2rem;
      font-weight: 800;
      color: #38bdf8;
      margin: 14px 0 18px;
    }
    .save-row {
      display: flex;
      gap: 8px;
      justify-content: center;
      flex-wrap: wrap;
      margin-bottom: 20px;
    }
    .save-row input {
      background: #090d16;
      color: #f8fafc;
      border: 1px solid #475569;
      border-radius: 10px;
      padding: 10px 14px;
      font-size: 0.95rem;
      min-width: 180px;
    }
    .btn {
      background: #38bdf8;
      color: #090d16;
      border: none;
      border-radius: 10px;
      padding: 11px 20px;
      font-size: 0.98rem;
      font-weight: 700;
      cursor: pointer;
    }
    .btn:hover {
      background: #7dd3fc;
    }
    .podium {
      text-align: left;
      background: #090d16;
      border: 1px solid #1e293b;
      border-radius: 12px;
      padding: 14px 16px;
      margin: 16px 0 20px;
    }
    .podium h3 {
      margin: 0 0 10px;
      font-size: 1rem;
      color: #e2e8f0;
    }
    .podium-item {
      padding: 6px 0;
      border-bottom: 1px solid #1e293b;
      font-size: 0.95rem;
      color: #cbd5e1;
    }
    .podium-item:last-child {
      border-bottom: none;
    }
  </style>
</head>
<body>
  <div class="container">
    <div id="quiz-view">
      <div class="top-bar">
        <div id="q-counter" class="q-counter">प्रश्न 1 / 25</div>
        <div id="timer" class="timer">10s</div>
      </div>
      <div id="question" class="question"></div>
      <div id="options" class="options"></div>
    </div>

    <div id="result-view" class="result-box" style="display: none;">
      <h2>केमिस्ट्री चैलेंज समाप्त</h2>
      <div id="rank-badge" class="rank-badge"></div>
      <div id="score-text" class="score-text"></div>

      <div class="save-row">
        <input id="player-name" type="text" placeholder="अपना नाम लिखें (Board के लिए)" />
        <button class="btn" onclick="saveScore()">1st / 2nd / 3rd बोर्ड में जोड़ें</button>
      </div>

      <div class="podium">
        <h3>शीर्ष 3 स्थान (1st / 2nd / 3rd)</h3>
        <div id="podium-list"></div>
      </div>

      <button class="btn" onclick="restartQuiz()">फिर से शुरू करें</button>
    </div>
  </div>

  <script>
    const quizData = [
      {
        q: "अभिक्रिया MnO2 + 4HCl → MnCl2 + 2H2O + Cl2 में ऑक्सीकृत (Oxidised) और अपचयित (Reduced) होने वाले पदार्थ क्रमशः कौन-से हैं?",
        options: [
          "HCl ऑक्सीकृत तथा MnO2 अपचयित होता है",
          "MnO2 ऑक्सीकृत तथा HCl अपचयित होता है",
          "केवल HCl ऑक्सीकृत होता है, कोई अपचयन नहीं होता",
          "MnCl2 ऑक्सीकृत तथा Cl2 अपचयित होता है"
        ],
        answer: 0
      },
      {
        q: "अभिक्रिया Fe2O3 + 2Al → Al2O3 + 2Fe को विस्थापन अभिक्रिया के साथ-साथ किस अन्य श्रेणी में रखा जाता है?",
        options: [
          "ऊष्माशोषी अपघटन अभिक्रिया",
          "ऊष्माक्षेपी रेडॉक्स (थर्मिट) अभिक्रिया",
          "द्वि-विस्थापन अवक्षेपण अभिक्रिया",
          "प्रकाश-रासायनिक संयोजन अभिक्रिया"
        ],
        answer: 1
      },
      {
        q: "जब लेड नाइट्रेट [Pb(NO3)2] को परखनली में प्रबलता से गर्म किया जाता है, तो भूरे रंग का धुआँ किस गैस के कारण निकलता है?",
        options: [
          "NO",
          "N2O",
          "NO2",
          "O2"
        ],
        answer: 2
      },
      {
        q: "सोडियम सल्फेट और बेरियम क्लोराइड के जलीय विलयन मिलाने पर श्वेत अवक्षेप बनता है। इस अभिक्रिया के संदर्भ में कौन-सा कथन सत्य है?",
        options: [
          "यह केवल एकल विस्थापन अभिक्रिया है और अवक्षेप NaCl का बनता है",
          "यह द्वि-विस्थापन अभिक्रिया है तथा अवक्षेप BaSO4 (बेरियम सल्फेट) का बनता है",
          "यह ऊष्माशोषी अभिक्रिया है तथा अवक्षेप Na2SO4 का बनता है",
          "इसमें आयनों का कोई विनिमय नहीं होता"
        ],
        answer: 1
      },
      {
        q: "चिप्स के पैकेट में नाइट्रोजन गैस भरने का मुख्य रासायनिक कारण क्या है?",
        options: [
          "नाइट्रोजन तेलों व वसाओं का ऑक्सीकरण रोककर विकृतगंधिता (Rancidity) से बचाती है",
          "नाइट्रोजन चिप्स में नमी बढ़ाकर उन्हें नरम रखती है",
          "नाइट्रोजन पैकेट के अंदर अम्लीय वातावरण बनाती है",
          "नाइट्रोजन प्रकाश संश्लेषण को तेज करती है"
        ],
        answer: 0
      },
      {
        q: "एक विलयन का pH मान 2.5 है और दूसरे का 5.5 है। इन दोनों विलयनों में H+(aq) आयन सांद्रता का अनुपात लगभग कितना होगा?",
        options: [
          "1000 : 1 (पहला विलयन 1000 गुना अधिक अम्लीय)",
          "3 : 1 (पहला विलयन 3 गुना अधिक अम्लीय)",
          "1 : 1000 (दूसरा विलयन 1000 गुना अधिक अम्लीय)",
          "2.5 : 5.5 (लगभग 2.2 गुना अधिक अम्लीय)"
        ],
        answer: 0
      },
      {
        q: "शुष्क HCl गैस नीले लिटमस पत्र का रंग क्यों नहीं बदलती, जबकि जलीय HCl विलयन रंग बदल देता है?",
        options: [
          "शुष्क अवस्था में HCl का क्वथनांक बहुत अधिक होता है",
          "जल की अनुपस्थिति में HCl आयनित होकर H+ आयन नहीं देता",
          "शुष्क HCl केवल लाल लिटमस को नीला करती है",
          "जल लिटमस के रंग को उदासीन कर देता है"
        ],
        answer: 1
      },
      {
        q: "अम्ल को जल में मिलाते समय हमेशा अम्ल को धीरे-धीरे जल में मिलाया जाता है, जल को सांद्र अम्ल में नहीं डाला जाता—क्यों?",
        options: [
          "यह प्रक्रिया अत्यधिक ऊष्माक्षेपी है; उल्टा करने पर स्थानीय ताप से विलयन उछलकर जलन कर सकता है",
          "अम्ल जल में तैरने लगता है और वाष्पित हो जाता है",
          "जल में अम्ल मिलाने से अम्ल की शक्ति बढ़ जाती है",
          "सांद्र अम्ल काँच की परखनली को तुरंत पिघला देता है"
        ],
        answer: 0
      },
      {
        q: "ब्लीचिंग पाउडर (CaOCl2) किस क्रिया से तैयार किया जाता है और हवा में खुला छोड़ने पर इसकी विरंजन क्षमता क्यों घटती है?",
        options: [
          "शुष्क बुझे चूने [Ca(OH)2] पर क्लोरीन गैस की क्रिया से; CO2 व नमी से अभिक्रिया कर Cl2 निकलने से",
          "कैल्शियम कार्बोनेट को गर्म करने से; ऑक्सीजन अवशोषित करने से",
          "जिप्सम को 373 K पर गर्म करने से; जलवाष्प खोने से",
          "सोडियम हाइड्रोजनकार्बोनेट को गर्म करने से; CO2 निकलने से"
        ],
        answer: 0
      },
      {
        q: "धोने का सोडा (Na2CO3·10H2O) को वायु में खुला छोड़ने पर यह सफेद चूर्ण में क्यों बदल जाता है?",
        options: [
          "क्रिस्टलन जल (10 अणु जल) खोने की घटना के कारण जिसे अपस्फुटन (Efflorescence) कहते हैं",
          "वायुमंडल की ऑक्सीजन से जलकर Na2O बनाने के कारण",
          "यह केवल 1000 K पर ही चूर्ण बनता है, हवा में नहीं",
          "जल के अणु जुड़ने से यह भारी होकर टूट जाता है"
        ],
        answer: 0
      },
      {
        q: "प्लास्टर ऑफ पेरिस (CaSO4·½H2O) जल मिलाने पर कठोर जिप्सम (CaSO4·2H2O) में क्यों परिवर्तित हो जाता है?",
        options: [
          "जल के अणुओं के साथ पुनः क्रिस्टलीकृत होकर ठोस जालक बनाने के कारण",
          "कैल्शियम सल्फेट के विघटन से कैल्शियम ऑक्साइड बनने के कारण",
          "कार्बन डाइऑक्साइड अवशोषित करने के कारण",
          "तापमान शून्य डिग्री से नीचे जाने के कारण"
        ],
        answer: 0
      },
      {
        q: "निम्नलिखित में से कौन-सा युग्म उभयधर्मी ऑक्साइड (Amphoteric Oxides) का सही उदाहरण है जो अम्ल और क्षार दोनों से अभिक्रिया करते हैं?",
        options: [
          "Na2O और K2O",
          "Al2O3 और ZnO",
          "CO2 और SO2",
          "CaO और MgO"
        ],
        answer: 1
      },
      {
        q: "मैग्नीशियम तनु HNO3 के साथ अभिक्रिया करके हाइड्रोजन गैस (H2) उत्पन्न करता है, जबकि अधिकांश अन्य धातुएँ HNO3 के साथ H2 क्यों नहीं बनातीं?",
        options: [
          "HNO3 एक प्रबल ऑक्सीकारक है जो उत्पन्न H2 को ऑक्सीकृत कर जल (H2O) बना देता है, पर Mg के साथ अति-तनु HNO3 पर अपवाद दिखता है",
          "HNO3 धातुओं से अभिक्रिया ही नहीं करता",
          "अन्य धातुएँ सक्रियता श्रेणी में हाइड्रोजन से नीचे होती हैं",
          "HNO3 केवल अधातुओं से अभिक्रिया करता है"
        ],
        answer: 0
      },
      {
        q: "एक्वा रेजिया (Aqua Regia) में सांद्र HCl और सांद्र HNO3 का आयतन अनुपात क्या होता है और यह सोना (Au) को क्यों घोल सकता है?",
        options: [
          "3 : 1 (HCl : HNO3); मिश्रण से नवजात क्लोरीन व NOCl बनकर अक्रिय धातुओं को घुलनशील संकुल में बदलते हैं",
          "1 : 3 (HCl : HNO3); केवल उच्च ताप के कारण",
          "1 : 1 (HCl : HNO3); केवल जल की अधिकता के कारण",
          "2 : 1 (HCl : HNO3); यह केवल क्षारीय प्रकृति का होता है"
        ],
        answer: 0
      },
      {
        q: "सक्रियता श्रेणी में नीचे स्थित धातुओं (जैसे Hg या Cu) के सल्फाइड अयस्कों से शुद्ध धातु प्राप्त करने का सही क्रम क्या है?",
        options: [
          "भर्जन (Roasting) → स्व-अपचयन (Auto-reduction) → विद्युत अपघटनी परिष्करण",
          "निस्तापन (Calcination) → कार्बन द्वारा अपचयन → चुंबकीय पृथक्करण",
          "विद्युत अपघटनी अपचयन → भर्जन → झाग प्लवन",
          "केवल जल से धोना और छानना"
        ],
        answer: 0
      },
      {
        q: "एल्युमिनियम के विद्युत अपघटनी परिष्करण (Electrolytic Refining) में एनोड, कैथोड और विद्युत-अपघट्य क्रमशः क्या लिए जाते हैं?",
        options: [
          "अशुद्ध Al (एनोड), शुद्ध Al की पतली पट्टी (कैथोड), तथा एल्युमिनियम लवण का विलयन",
          "शुद्ध Al (एनोड), अशुद्ध Al (कैथोड), तथा शुद्ध आसुत जल",
          "कार्बन छड़ (एनोड), लोहे की छड़ (कैथोड), तथा NaCl विलयन",
          "ताँबा (एनोड), जस्ता (कैथोड), तथा H2SO4 विलयन"
        ],
        answer: 0
      },
      {
        q: "लोहे पर जस्ते (Zinc) की परत चढ़ाने की प्रक्रिया (Galvanisation) में जस्ता क्षतिग्रस्त होने पर भी लोहे को जंग लगने से क्यों बचाता है?",
        options: [
          "जस्ता लोहे की तुलना में अधिक क्रियाशील है, इसलिए वह स्वयं पहले ऑक्सीकृत होता है (बलिदानी सुरक्षा)",
          "जस्ता हवा को लोहे तक पहुँचने से रोककर लोहे को निष्क्रिय कर देता है",
          "जस्ता और लोहा मिलकर अम्ल को उदासीन कर देते हैं",
          "जस्ता जंग को वापस शुद्ध लोहे में बदल देता है"
        ],
        answer: 0
      },
      {
        q: "कार्बन में शृंखलन (Catenation) का गुण अन्य तत्वों की तुलना में सर्वाधिक प्रबल क्यों होता है?",
        options: [
          "छोटे परमाणु आकार के कारण C–C एकल सहसंयोजक बंध अत्यंत प्रबल व स्थायी होता है",
          "कार्बन आयनिक बंध सबसे तेजी से बनाता है",
          "कार्बन की संयोजकता 2 होती है",
          "कार्बन एक उत्कृष्ट गैस है"
        ],
        answer: 0
      },
      {
        q: "C4H10 (ब्यूटेन) के कितने संरचनात्मक समावयवी (Structural Isomers) संभव हैं?",
        options: [
          "1",
          "2 (n-ब्यूटेन और आइसोब्यूटेन / 2-मेथिलप्रोपेन)",
          "3",
          "4"
        ],
        answer: 1
      },
      {
        q: "इथेनॉल (C2H5OH) को अधिक मात्रा में सांद्र H2SO4 के साथ 443 K पर गर्म करने पर मुख्य उत्पाद क्या बनता है और H2SO4 यहाँ किस रूप में कार्य करता है?",
        options: [
          "एथीन (C2H4); निर्जलीकारक (Dehydrating agent) के रूप में",
          "एथेन (C2H6); अपचायक के रूप में",
          "एथेनॉलिक अम्ल (CH3COOH); उत्प्रेरक के रूप में",
          "मेथेन (CH4); विरंजक के रूप में"
        ],
        answer: 0
      },
      {
        q: "जब एथेनॉइक अम्ल (CH3COOH) और इथेनॉल (C2H5OH) को अम्ल उत्प्रेरक की उपस्थिति में गर्म किया जाता है, तो बनने वाले यौगिक की क्या विशेषता होती है?",
        options: [
          "यह एस्टर होता है जिसकी सुगंध फलों जैसी होती है तथा NaOH से अभिक्रिया कर साबुन/लवण देता है",
          "यह एल्काइन होता है जो नीली ज्वाला से जलता है",
          "यह एक प्रबल अकार्बनिक अम्ल है",
          "यह जल में घुलकर तुरंत हाइड्रोजन गैस छोड़ता है"
        ],
        answer: 0
      },
      {
        q: "कठोर जल (Hard Water) में साबुन झाग क्यों नहीं बनाता, जबकि अपमार्जक (Detergent) कठोर जल में भी आसानी से झाग बनाते हैं?",
        options: [
          "साबुन कठोर जल के Ca2+ व Mg2+ आयनों से क्रिया कर अघुलनशील मैल (Scum) बनाता है; अपमार्जक के कैल्शियम/मैग्नीशियम लवण जल में घुलनशील रहते हैं",
          "साबुन केवल ठंडे जल में घुलता है और अपमार्जक केवल गर्म जल में",
          "अपमार्जक में कार्बन परमाणु नहीं होते",
          "कठोर जल का pH 14 होता है जो साबुन को नष्ट कर देता है"
        ],
        answer: 0
      },
      {
        q: "संतृप्त हाइड्रोकार्बन को वायु में जलाने पर प्रायः स्वच्छ नीली ज्वाला दिखती है, जबकि असंतृप्त हाइड्रोकार्बन जलाने पर पीली कालिखयुक्त (Sooty) ज्वाला क्यों दिखती है?",
        options: [
          "असंतृप्त हाइड्रोकार्बन में कार्बन का प्रतिशत अधिक होता है जिससे सामान्य वायु में अपूर्ण दहन से बिना जले कार्बन कण (कालिख) बनते हैं",
          "संतृप्त हाइड्रोकार्बन में ऑक्सीजन पहले से मौजूद होती है",
          "असंतृप्त हाइड्रोकार्बन कभी जलते ही नहीं हैं",
          "नीली ज्वाला केवल ठंडी होती है और कोई ऊष्मा नहीं देती"
        ],
        answer: 0
      },
      {
        q: "मिसेल (Micelle) संरचना में साबुन के अणुओं का अभिविन्यास (Orientation) तेल या ग्रीस की बूँद के चारों ओर कैसा होता है?",
        options: [
          "जलरागी (Hydrophilic) आयनिक सिरा बाहर जल की ओर तथा जलविरागी (Hydrophobic) हाइड्रोकार्बन पूँछ अंदर तेल/ग्रीस की ओर होती है",
          "जलविरागी पूँछ बाहर जल की ओर तथा जलरागी सिरा अंदर तेल की ओर होता है",
          "दोनों सिरे पूरी तरह बाहर की ओर रहते हैं",
          "साबुन के अणु तेल के अंदर घुलकर लुप्त हो जाते हैं"
        ],
        answer: 0
      },
      {
        q: "एक सजातीय श्रेणी (Homologous Series) के क्रमागत सदस्यों (जैसे CH3OH और C2H5OH) के अणु द्रव्यमान में कितना अंतर होता है?",
        options: [
          "14 u (एक –CH2– समूह के अंतर के कारण)",
          "18 u (एक H2O अणु के अंतर के कारण)",
          "28 u (दो कार्बन परमाणुओं के अंतर के कारण)",
          "2 u (केवल दो हाइड्रोजन परमाणुओं के अंतर के कारण)"
        ],
        answer: 0
      }
    ];

    const STORAGE_KEY = "chem_10_quiz_top3_v1";
    let currentIndex = 0;
    let score = 0;
    let timeLeft = 10;
    let timerId = null;

    const quizView = document.getElementById("quiz-view");
    const resultView = document.getElementById("result-view");
    const qCounterEl = document.getElementById("q-counter");
    const timerEl = document.getElementById("timer");
    const questionEl = document.getElementById("question");
    const optionsEl = document.getElementById("options");
    const rankBadgeEl = document.getElementById("rank-badge");
    const scoreTextEl = document.getElementById("score-text");
    const podiumListEl = document.getElementById("podium-list");

    function updateTimerUI() {
      timerEl.textContent = `${timeLeft}s`;
      if (timeLeft <= 3) {
        timerEl.classList.add("urgent");
      } else {
        timerEl.classList.remove("urgent");
      }
    }

    function startQuestionTimer() {
      clearInterval(timerId);
      timeLeft = 10;
      updateTimerUI();

      timerId = setInterval(() => {
        if (timeLeft > 1) {
          timeLeft--;
          updateTimerUI();
        } else {
          clearInterval(timerId);
          timeLeft = 0;
          updateTimerUI();
          goToNextQuestion();
        }
      }, 1000);
    }

    function selectOption(idx) {
      clearInterval(timerId);
      if (idx === quizData[currentIndex].answer) {
        score++;
      }
      goToNextQuestion();
    }

    function goToNextQuestion() {
      currentIndex++;
      if (currentIndex < quizData.length) {
        renderQuestion();
      } else {
        showResult();
      }
    }

    function renderQuestion() {
      const item = quizData[currentIndex];
      qCounterEl.textContent = `प्रश्न ${currentIndex + 1} / ${quizData.length}`;
      questionEl.textContent = item.q;
      optionsEl.innerHTML = "";

      item.options.forEach((optText, idx) => {
        const btn = document.createElement("button");
        btn.className = "option-btn";
        btn.textContent = optText;
        btn.onclick = () => selectOption(idx);
        optionsEl.appendChild(btn);
      });

      startQuestionTimer();
    }

    function getTierLabel(sc) {
      if (sc >= 18) return "1st स्तर (प्रथम / गोल्ड टीयर)";
      if (sc >= 11) return "2nd स्तर (द्वितीय / सिल्वर टीयर)";
      return "3rd स्तर (तृतीय / ब्रॉन्ज़ टीयर)";
    }

    function getLeaderboard() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        return raw ? JSON.parse(raw) : [];
      } catch {
        return [];
      }
    }

    function renderPodium() {
      const board = getLeaderboard()
        .sort((a, b) => b.score - a.score)
        .slice(0, 3);

      if (board.length === 0) {
        podiumListEl.innerHTML = '<div class="podium-item">अभी कोई स्कोर दर्ज नहीं है। ऊपर नाम लिखकर जोड़ें।</div>';
        return;
      }

      const labels = ["1st (प्रथम)", "2nd (द्वितीय)", "3rd (तृतीय)"];
      podiumListEl.innerHTML = board
        .map((entry, i) => `<div class="podium-item"><strong>${labels[i]}:</strong> ${entry.name} — ${entry.score} / ${quizData.length}</div>`)
        .join("");
    }

    function saveScore() {
      const nameInput = document.getElementById("player-name");
      const name = (nameInput.value || "").trim() || "खिलाड़ी";
      const board = getLeaderboard();
      board.push({ name, score });
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(board));
      } catch {}
      nameInput.value = "";
      renderPodium();
    }

    function showResult() {
      clearInterval(timerId);
      quizView.style.display = "none";
      resultView.style.display = "block";
      rankBadgeEl.textContent = getTierLabel(score);
      scoreTextEl.textContent = `स्कोर: ${score} / ${quizData.length}`;
      renderPodium();
    }

    function restartQuiz() {
      clearInterval(timerId);
      currentIndex = 0;
      score = 0;
      resultView.style.display = "none";
      quizView.style.display = "block";
      renderQuestion();
    }

    renderQuestion();
  </script>
</body>
</html>
