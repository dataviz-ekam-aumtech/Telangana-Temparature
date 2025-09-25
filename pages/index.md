---
title:  Telangana Temperature Data known Knowns
---

```sql filter
select distinct district
from temparature_data.temparature
```


```sql kpi
select distinct mandal 
from temparature_data.temparature
where district  = '${inputs.district.value}'
```

```sql kpi1
select sum(temp_min) as min
from temparature_data.temparature
where district  = '${inputs.district.value}'
```

```sql kpi2
select sum(temp_max) as max
from temparature_data.temparature
where district  = '${inputs.district.value}'
```

```sql areachart
select extract(month from date::date) as month,
'temp_min' as tmin,sum(temp_min) as min
from temparature_data.temparature
where district  = '${inputs.district.value}'
group by 1
union
select extract(month from date::date) as month,
'temp_max' as tmin,sum(temp_max) as min
from temparature_data.temparature
where district  = '${inputs.district.value}'
group by 1
```

```sql piechart 
select mandal,sum(temp_min) as tmin
from temparature_data.temparature
where district  = '${inputs.district.value}'
group by 1
limit 8
```

```sql pie_data
select mandal as name, tmin as value
from ${piechart}
```


```sql funnel
select mandal,sum(temp_max) as tmax
from temparature_data.temparature
where district  = '${inputs.district.value}'
group by 1
order by 2 desc
limit 5
```


<style>
.bar-chart-container{
    border-radius: 10px;
    padding: 20px;
    box-shadow: 6px 7px 30px rgba(5, 0, 0, 0.1);
    margin: auto;
    background-color:#EBE8DB;
    margin: 8px;
}

.main-containerf{
  border-radius: 10px;
    padding: 20px;
    box-shadow: 6px 7px 30px rgba(5, 0, 0, 0.1);
    margin: auto;
    background-color:#C1CFA1;
    margin: 8px;

}

.kpi-container2{
    border-radius: 10px;
    padding: 20px;
    box-shadow: 6px 7px 30px rgba(5, 0, 0, 0.1);
    margin: auto;
    text-align:center;
    background-color:#EBE8DB;
    margin: 8px;
  }
  /* Container to hold the carousel items */
.carousel-container {
  position: relative;
  overflow: hidden; /* Hide elements that are out of bounds */

}

/* Styling for each carousel item */
.carousel-item {
  display: none; /* Hide all items by default */
  transition: transform 0.1s ease-in-out; /* Smooth transition for sliding */
}
.carousel-item2 {
  
  transition: transform 0.1s ease-in-out; /* Smooth transition for sliding */
}
.carousel-item3 {
  
  transition: transform 0.1s ease-in-out; /* Smooth transition for sliding */
}
.carousel-item4 {
  
  transition: transform 0.1s ease-in-out; /* Smooth transition for sliding */
}
.carousel-item5 {
  
  transition: transform 0.1s ease-in-out; /* Smooth transition for sliding */
}
.none{
display: none; /* Hide all items by default */
}

.carousel-item.active {
  display: block; /* Show the active item */
}

/* Pagination controls (optional) */
.pagination-container {
  margin-top: 20px;
  display: flex;
  justify-content: center;
}

.button {
  cursor: pointer;
  border: none;
  padding: 10px 15px;
  margin: 0 5px;
  border-radius: 5px;
}

.button:hover {
  background-color: #B2C9AD;
}
</style>








<div class="main-containerf">
<h2 style="text-align: center;font-weight:bold; font-size: 25px; margin-bottom: 25px;">Telangana Temperature Known Knowns
</h2>

<Grid cols=4>
<div class="kpi-container2">
<Dropdown
    name=district
    data={filter}
    value=district
    title=District
/>
</div>



<div class="kpi-container2">
<BigValue 
  data={kpi} 
  value=mandal
/>
</div>

<div class="kpi-container2">
<BigValue 
  data={kpi1} 
  value=min
/>
</div>

<div class="kpi-container2">
<BigValue 
  data={kpi2} 
  value=max
/>
</div>

</Grid>






<div id="tempCarousel" class="carousel slide carousel-container bar-chart-container" data-bs-ride="carousel">

  <!-- Indicators -->
  <div class="carousel-indicators">
    <button type="button" data-bs-target="#tempCarousel" data-bs-slide-to="0" class="active"></button>
    <button type="button" data-bs-target="#tempCarousel" data-bs-slide-to="1"></button>
    <button type="button" data-bs-target="#tempCarousel" data-bs-slide-to="2"></button>
    <button type="button" data-bs-target="#tempCarousel" data-bs-slide-to="3"></button>
  </div>

  <!-- Carousel inner -->
  <div class="carousel-inner">

    <!-- Chart Slide -->
    <div class="carousel-item active" id="barchart-container">
      <h2 style="text-align: center; font-weight: bold; font-size: 18px; margin-bottom: 25px;">Month Wise Min and Max Temperature</h2>
      <AreaChart 
        data={areachart}
        x=month
        y=min
        labels=true
        series=tmin
        echartsOptions={{
          backgroundColor:'transparent'
        }}
        colorPalette={["#706D54","#B1C29E"]}
      />
    </div>

    <!-- English Story -->
    <div class="carousel-item" id="barchart-story">
      <h2 class="text-center font-bold text-lg mb-4">Month wise Min and Max Temperature</h2>
      <ul style="padding-left: 20px;">
        <li>This dataset provides temperature trends across different months, helping in climate pattern analysis.</li>
        <li>Understanding monthly temperature variations is crucial for agricultural planning and irrigation scheduling.</li>
        <li>Extreme temperature changes affect soil moisture levels and water requirements for crops.</li>
        <li>The data is collected from various weather stations across Telangana, ensuring accurate and diverse readings.</li>
        <li>By analyzing the trends, authorities can implement heat wave alerts and early warnings.</li>
        <li>Minimum temperatures help in identifying cold spells, while maximum temperatures indicate heat wave risks.</li>
        <li>This dataset is beneficial for farmers, researchers, and policymakers to study climate impact.</li>
        <li>Data collected can assist in long-term climatic trend assessments and future projections.</li>
        <li>With detailed temperature analysis, irrigation management can be optimized based on weather conditions.</li>
        <li>Accurate data also helps in predicting and mitigating drought conditions effectively.</li>
        <li>Temperature variations directly influence livestock health and dairy production.</li>
        <li>Industries relying on weather-sensitive processes can optimize production schedules accordingly.</li>
        <li>Energy consumption patterns are influenced by temperature trends, impacting power generation and distribution.</li>
        <li>Urban planning authorities can utilize temperature data for better heat island effect mitigation.</li>
        <li>Historical temperature records contribute to understanding climate change at the regional level.</li>
        <li>Cold wave and heat wave predictions based on past data help in preparedness planning.</li>
        <li>Disaster management authorities can use this data to develop contingency measures.</li>
        <li>Data-driven climate policies can be formulated for sustainable development goals.</li>
        <li>Residents can plan their daily activities more effectively by understanding temperature trends.</li>
      </ul>
    </div>

    <!-- Telugu Story -->
    <div class="carousel-item" id="barchart-story-telugu">
      <h2 class="text-center font-bold text-lg mb-4">నెలవారీ కనిష్ట మరియు గరిష్ట ఉష్ణోగ్రతలు</h2>
      <ul style="padding-left: 20px;">
        <li>ఈ డేటాసెట్ వివిధ నెలలలో ఉష్ణోగ్రత మార్పులను విశ్లేషించడానికి ఉపయోగపడుతుంది.</li>
        <li>వ్యవసాయ ప్రణాళిక మరియు నీరు నిర్వహణలో ఇది ముఖ్యమైన పాత్ర పోషిస్తుంది.</li>
        <li>అతి తక్కువ లేదా అధిక ఉష్ణోగ్రతలు నేల తేమ స్థాయిలను ప్రభావితం చేస్తాయి.</li>
        <li>తెలంగాణలోని వాతావరణ కేంద్రాల నుంచి సమాచారం సేకరించబడింది.</li>
        <li>ఉష్ణోగ్రత విశ్లేషణ ద్వారా వ్యవసాయదారులు సమర్థవంతమైన నిర్ణయాలు తీసుకోవచ్చు.</li>
        <li>కనిష్ట ఉష్ణోగ్రతలు చలికాలపు ప్రభావాన్ని అంచనా వేయడానికి సహాయపడతాయి.</li>
        <li>ఈ డేటా పరిశోధకులు, పాలసీ మేకర్స్ కు ఎంతో ఉపయోగకరం.</li>
        <li>ఉష్ణోగ్రత మార్పులు నీటి వాడకాన్ని ప్రభావితం చేస్తాయి.</li>
        <li>ఈ డేటా మునుపటి కాలపు వాతావరణ పరిస్థితులపై విశ్లేషణకు ఉపయోగపడుతుంది.</li>
        <li>వాతావరణం ఆధారంగా విద్యుత్ వినియోగ ధోరణులను అంచనా వేయవచ్చు.</li>
        <li>వాతావరణ మార్పుల ప్రభావాన్ని అంచనా వేయడానికి ఉపయోగపడే డేటా.</li>
        <li>పారిశ్రామిక రంగం ఉష్ణోగ్రత ఆధారంగా ఉత్పత్తిని ప్రణాళిక చేసుకోవచ్చు.</li>
        <li>శాస్త్రీయ అధ్యయనాలకు మరియు వాతావరణ నిర్వహణకు ఉపయోగపడే డేటా.</li>
        <li>పర్యావరణ మార్పులపై దీర్ఘకాలిక విశ్లేషణకు ఈ డేటా దోహదపడుతుంది.</li>
      </ul>
    </div>

    <!-- Hindi Story -->
    <div class="carousel-item" id="barchart-story-hindi">
      <h2 class="text-center font-bold text-lg mb-4">महीनेवार न्यूनतम और अधिकतम तापमान</h2>
      <ul style="padding-left: 20px;">
        <li>यह डेटा विभिन्न महीनों में तापमान प्रवृत्तियों का विश्लेषण करने में मदद करता है।</li>
        <li>कृषि योजना और सिंचाई प्रबंधन के लिए यह डेटा बहुत महत्वपूर्ण है।</li>
        <li>अत्यधिक तापमान परिवर्तन मिट्टी की नमी के स्तर को प्रभावित करते हैं।</li>
        <li>तापमान डेटा हीट वेव और कोल्ड वेव चेतावनी जारी करने में सहायक होता है।</li>
        <li>यह जानकारी किसानों, शोधकर्ताओं और नीति निर्माताओं के लिए उपयोगी है।</li>
        <li>पशुधन और डेयरी उत्पादन सीधे तापमान से प्रभावित होते हैं।</li>
        <li>ऊर्जा खपत के पैटर्न तापमान में बदलाव के साथ बदलते हैं।</li>
        <li>शहर की योजना में तापमान डेटा का उपयोग शहरी ऊष्मा द्वीप प्रभाव को कम करने में किया जाता है।</li>
        <li>तापमान डेटा मौसम परिवर्तन और जलवायु परिवर्तन पर दीर्घकालिक अध्ययन के लिए सहायक है।</li>
        <li>यह डेटा जलवायु नीति निर्माण में सहायता कर सकता है।</li>
      </ul>
    </div>

  </div>
</div>





<Grid cols=2>
   <!-- Bootstrap Carousel -->
<div id="chartCarousel" class="carousel slide bar-chart-container" data-bs-ride="carousel">

  <!-- Carousel Indicators -->
  <div class="carousel-indicators">
    <button type="button" data-bs-target="#chartCarousel" data-bs-slide-to="0" class="active"></button>
    <button type="button" data-bs-target="#chartCarousel" data-bs-slide-to="1"></button>
    <button type="button" data-bs-target="#chartCarousel" data-bs-slide-to="2"></button>
    <button type="button" data-bs-target="#chartCarousel" data-bs-slide-to="3"></button>
  </div>

  <!-- Carousel Inner -->
  <div class="carousel-inner">

    <!-- Chart Slide -->
    <div class="carousel-item active" id="treemap-container">
      <h2 class="text-center font-bold text-lg mb-4">Percentage of Mandals Across Temp_Max</h2>
      <div id="chart-container">
        <ECharts config={
          { color:["#706D54","#818C78","#5C7285","#B1C29E","#818C78","#A5BFCC","#C1BAA1","#E9EED9"],
            backgroundColor:'transparent',
            tooltip: { formatter: '{b}: {c} ({d}%)' },
            series: [{ type: 'pie', data: [...pie_data] }]
          }
        }/>
      </div>
    </div>

    <!-- Story in English -->
    <div class="carousel-item" id="treemap-story">
      <h2 class="text-center font-bold text-lg mb-4">Percentage of Mandals Across Temp_Min</h2>
      <ul style="padding-left: 20px; text-align: left;">
        <li>The dataset provides a comprehensive overview of temperature variations across different mandals in Telangana.</li>
        <li>It contains data on both minimum and maximum temperatures recorded over time.</li>
        <li>Temperature values are sourced from multiple weather monitoring stations.</li>
        <li>The dataset spans January 2023 to February 2025, ensuring broad coverage.</li>
        <li>Charts represent percentage-based comparisons across mandals.</li>
        <li>This data helps identify seasonal and regional differences in climate.</li>
        <li>It supports agricultural decision-making and crop planning strategies.</li>
        <li>Water conservation and irrigation management can be optimized using this data.</li>
        <li>Urban mandals show higher temperature variations than rural ones.</li>
        <li>Extreme weather conditions can be highlighted for policy intervention.</li>
        <li>Nighttime cooling trends are studied via minimum temperature patterns.</li>
        <li>Daytime heatwaves are monitored using maximum temperature variations.</li>
        <li>Farmers can adapt planting schedules based on climate insights.</li>
        <li>Disaster management teams can prepare for extreme temperature zones.</li>
        <li>The dataset is also useful for non-commercial research purposes.</li>
        <li>Continuous monitoring enhances understanding of climate change.</li>
        <li>District-level aggregation reveals macro-level weather shifts.</li>
        <li>Local communities benefit from awareness of climate challenges.</li>
        <li>Policymakers can use the data to design sustainability programs.</li>
        <li>Overall, this dataset strengthens climate resilience strategies.</li>
      </ul>
    </div>

    <!-- Story in Telugu -->
    <div class="carousel-item" id="treemap-story-telugu">
      <h2 class="text-center font-bold text-lg mb-4">మండలాల శాతం Temp_Min అంతటా</h2>
      <ul style="padding-left: 20px; text-align: left;">
        <li>ఈ డేటాసెట్ తెలంగాణలోని మండలాల ఉష్ణోగ్రత మార్పులపై సమగ్ర అవగాహన అందిస్తుంది.</li>
        <li>కనీసం మరియు గరిష్ట ఉష్ణోగ్రతలు వాతావరణ కేంద్రాల నుండి సేకరించబడ్డాయి.</li>
        <li>జనవరి 2023 నుండి ఫిబ్రవరి 2025 వరకు విస్తరించిన డేటా ఇది.</li>
        <li>ప్రతి మండలంలో ఉష్ణోగ్రత శాతం లెక్కల ఆధారంగా విశ్లేషించబడింది.</li>
        <li>వ్యవసాయం మరియు సాగునీటి ప్రణాళికలలో ఇది సహాయపడుతుంది.</li>
        <li>గ్రామీణ మరియు పట్టణ మండలాలలో వాతావరణ భిన్నత్వం కనిపిస్తుంది.</li>
        <li>కనీస ఉష్ణోగ్రతలు రాత్రివేళ వాతావరణ స్థితిని తెలియజేస్తాయి.</li>
        <li>గరిష్ట ఉష్ణోగ్రతలు పగటి వేళ తాపన ప్రభావాన్ని చూపిస్తాయి.</li>
        <li>ఈ డేటా రైతులకు పంటల యాజమాన్యంలో ఉపయుక్తంగా ఉంటుంది.</li>
        <li>జిల్లా స్థాయి విశ్లేషణ వాతావరణ మార్పులను అర్థం చేసుకోవడానికి సహాయపడుతుంది.</li>
        <li>క్లైమేట్ మార్పులను అంచనా వేసే విధాన నిర్ణయాలలో ఇది కీలకం.</li>
        <li>అత్యధిక ఉష్ణోగ్రత మార్పులు జోక్యం అవసరమని సూచిస్తాయి.</li>
        <li>ప్రకృతి విపత్తుల సిద్ధతలో ఈ సమాచారం ఉపయుక్తమవుతుంది.</li>
        <li>సంస్కరణాత్మక వ్యవసాయ చర్యలకు ఇది మద్దతు ఇస్తుంది.</li>
        <li>పరిశోధకులు ఈ డేటాను అకాడమిక్ ఉపయోగాల కోసం వినియోగించవచ్చు.</li>
        <li>పర్యావరణ స్థిరత్వం పెంపుకు నిరంతర పర్యవేక్షణ అవసరం.</li>
        <li>ప్రజల్లో వాతావరణ మార్పులపై అవగాహన పెరుగుతుంది.</li>
        <li>పాలసీ రూపకల్పనలో దీని ఉపయోగం విస్తృతంగా ఉంటుంది.</li>
        <li>స్థానిక పరిస్థితులను అర్థం చేసుకోవడానికి ఇది కీలక ఆధారం.</li>
        <li>భవిష్యత్తు వాతావరణ స్థిరత్వాన్ని బలోపేతం చేస్తుంది.</li>
      </ul>
    </div>

    <!-- Story in Hindi -->
    <div class="carousel-item" id="treemap-story-hindi">
      <h2 class="text-center font-bold text-lg mb-4">मंडलों में न्यूनतम तापमान प्रतिशत</h2>
      <ul style="padding-left: 20px; text-align: left;">
        <li>यह डेटासेट तेलंगाना के विभिन्न मंडलों में तापमान भिन्नताओं का विश्लेषण प्रस्तुत करता है।</li>
        <li>न्यूनतम और अधिकतम तापमान की जानकारी इसमें शामिल है।</li>
        <li>जनवरी 2023 से फरवरी 2025 तक की अवधि को कवर करता है।</li>
        <li>चार्ट प्रतिशत वितरण के आधार पर तुलना दर्शाते हैं।</li>
        <li>कृषि और सिंचाई योजना में सहायता करता है।</li>
        <li>शहरी क्षेत्रों में तापमान में अधिक उतार-चढ़ाव देखा गया।</li>
        <li>ग्रामीण क्षेत्रों में अपेक्षाकृत स्थिर रुझान पाए गए।</li>
        <li>न्यूनतम तापमान से रात के मौसम की जानकारी मिलती है।</li>
        <li>अधिकतम तापमान से दिन की गर्मी का अध्ययन किया जाता है।</li>
        <li>कृषक इस डेटा से फसल चक्र की योजना बना सकते हैं।</li>
        <li>जल संरक्षण और आपदा प्रबंधन में सहायक है।</li>
        <li>जलवायु परिवर्तन के प्रभावों को पहचानने में मदद करता है।</li>
        <li>कुछ मंडलों में चरम मौसम हस्तक्षेप की आवश्यकता दर्शाता है।</li>
        <li>स्थानीय मौसम स्टेशन वास्तविक समय में डेटा प्रदान करते हैं।</li>
        <li>यह शोध और नीति निर्धारण के लिए उपयोगी है।</li>
        <li>जिला स्तर पर जलवायु पैटर्न को समझने में सहायक है।</li>
        <li>सतत विकास लक्ष्यों की प्राप्ति में योगदान देता है।</li>
        <li>जलवायु परिवर्तन जागरूकता बढ़ाने में मदद करता है।</li>
        <li>लंबी अवधि में पर्यावरणीय स्थिरता को सुदृढ़ करता है।</li>
        <li>यह डेटासेट जलवायु नीति और योजना में आधारभूत भूमिका निभाता है।</li>
      </ul>
    </div>

  </div>
</div>






<!-- Bootstrap Carousel -->
<div id="pieChartCarousel" class="carousel slide bar-chart-container" data-bs-ride="carousel">

  <!-- Carousel Indicators -->
  <div class="carousel-indicators">
    <button type="button" data-bs-target="#pieChartCarousel" data-bs-slide-to="0" class="active"></button>
    <button type="button" data-bs-target="#pieChartCarousel" data-bs-slide-to="1"></button>
    <button type="button" data-bs-target="#pieChartCarousel" data-bs-slide-to="2"></button>
    <button type="button" data-bs-target="#pieChartCarousel" data-bs-slide-to="3"></button>
  </div>

  <!-- Carousel Inner -->
  <div class="carousel-inner">

    <!-- Funnel Chart Slide -->
    <div class="carousel-item active" id="piechart-container">
      <h2 class="text-center font-bold text-lg mb-4">Top 5 Location Wise temp_max</h2>
      <div id="chart-container">
        <FunnelChart 
          data={funnel} 
          nameCol="mandal"
          valueCol="tmax"
          echartsOptions={{ backgroundColor:'transparent' }}
          colorPalette={["#706D54","#818C78","#5C7285","#B1C29E","#818C78","#A5BFCC","#C1BAA1","#E9EED9"]}
        />
      </div>
    </div>

    <!-- Story in English -->
    <div class="carousel-item" id="piechart-story">
      <h2 class="text-center font-bold text-lg mb-4">Top 5 Location Wise temp_max</h2>
      <ul style="padding-left: 20px;">
        <li>The Telangana Temperature Data (2023-2025) records the maximum temperature across different mandals.</li>
        <li>The dataset includes readings from multiple weather stations in Telangana.</li>
        <li>Data is collected daily from January 2023 to February 2025.</li>
        <li>Readings are in Celsius for uniformity.</li>
        <li>Helps in studying regional climate variations.</li>
        <li>Maximum temperatures differ greatly across mandals.</li>
        <li>Charts highlight extreme zones clearly.</li>
        <li>Useful for government climate assessments.</li>
        <li>Industries and agriculture can use this for planning.</li>
        <li>High heat often links with rainfall changes.</li>
        <li>Important for disaster preparedness and warnings.</li>
        <li>Supports non-commercial research work.</li>
        <li>Researchers can study climate change impacts.</li>
        <li>Helps detect heatwave-prone areas.</li>
        <li>Vital for water resource and irrigation planning.</li>
        <li>Essential to track climate change in Telangana.</li>
        <li>Impacts both human health and farming yields.</li>
        <li>Telangana State Development Planning Society maintains the dataset.</li>
        <li>Assists urban planners with heat resilience.</li>
      </ul>
    </div>

    <!-- Story in Telugu -->
    <div class="carousel-item" id="piechart-story-telugu">
      <h2 class="text-center font-bold text-lg mb-4">టాప్ 5 ప్రదేశాలు temp_max ఆధారంగా</h2>
      <ul style="padding-left: 20px;">
        <li>తెలంగాణ ఉష్ణోగ్రత డేటా (2023-2025) వివిధ మండలాలలో గరిష్ట ఉష్ణోగ్రతలను నమోదు చేస్తుంది.</li>
        <li>అనేక వాతావరణ స్టేషన్ల నుండి డేటా సేకరించబడింది.</li>
        <li>రోజువారీగా జనవరి 2023 నుండి ఫిబ్రవరి 2025 వరకు డేటా లభిస్తుంది.</li>
        <li>ఉష్ణోగ్రతలు కెల్సియస్‌లో నమోదు చేయబడ్డాయి.</li>
        <li>ప్రాంతీయ వాతావరణ మార్పులను అర్థం చేసుకోవడానికి ఉపయోగకరం.</li>
        <li>మండలాల మధ్య గరిష్ట ఉష్ణోగ్రతలు విస్తారంగా మారుతాయి.</li>
        <li>డేటా విజువలైజేషన్ తీవ్ర ఉష్ణోగ్రత ప్రాంతాలను చూపిస్తుంది.</li>
        <li>ప్రభుత్వ ఏజెన్సీలు వాతావరణ ప్రణాళికలో వినియోగిస్తాయి.</li>
        <li>వ్యవసాయ మరియు పరిశ్రమ రంగాలకు ఉపయుక్తం.</li>
        <li>అధిక ఉష్ణోగ్రతలు వర్షపాతం మార్పులను ప్రభావితం చేస్తాయి.</li>
        <li>విపత్తు సిద్ధతలో కీలకం.</li>
        <li>పరిశోధనల కోసం కూడా ఉపయోగపడుతుంది.</li>
        <li>శాస్త్రవేత్తలు ఉష్ణోగ్రత ధోరణులను విశ్లేషిస్తారు.</li>
        <li>ఉష్ణతరంగ ప్రభావిత ప్రాంతాలను గుర్తించవచ్చు.</li>
        <li>నీటి వనరుల ప్రణాళికలో ముఖ్యమైనది.</li>
        <li>వాతావరణ మార్పులను ట్రాక్ చేయడానికి అవసరం.</li>
        <li>మానవ ఆరోగ్యంపై ప్రభావం చూపుతుంది.</li>
        <li>రైతుల ఉత్పాదకతపై ప్రభావం ఉంటుంది.</li>
        <li>పట్టణ ప్రణాళికలో ఈ డేటా ఉపయోగపడుతుంది.</li>
      </ul>
    </div>

    <!-- Story in Hindi -->
    <div class="carousel-item" id="piechart-story-hindi">
      <h2 class="text-center font-bold text-lg mb-4">शीर्ष 5 स्थान temp_max के आधार पर</h2>
      <ul style="padding-left: 20px;">
        <li>तेलंगाना तापमान डेटा (2023-2025) विभिन्न मंडलों में अधिकतम तापमान रिकॉर्ड करता है।</li>
        <li>यह डेटा कई मौसम स्टेशनों से संकलित है।</li>
        <li>जनवरी 2023 से फरवरी 2025 तक प्रतिदिन डेटा एकत्रित किया गया।</li>
        <li>तापमान सेल्सियस में दर्ज है।</li>
        <li>यह डेटा क्षेत्रीय जलवायु परिवर्तनों को समझने में सहायक है।</li>
        <li>मंडलों के बीच अधिकतम तापमान काफी अलग-अलग है।</li>
        <li>चार्ट चरम तापमान वाले क्षेत्रों की पहचान करते हैं।</li>
        <li>सरकारी एजेंसियां योजना और आकलन के लिए इसका उपयोग करती हैं।</li>
        <li>कृषि और उद्योग क्षेत्र के लिए उपयोगी है।</li>
        <li>तेज़ गर्मी वर्षा पैटर्न को प्रभावित करती है।</li>
        <li>आपदा प्रबंधन में सहायक है।</li>
        <li>जलवायु अध्ययन के लिए उपयोगी है।</li>
        <li>वैज्ञानिक तापमान रुझानों का विश्लेषण करते हैं।</li>
        <li>हीटवेव प्रभावित क्षेत्र चिन्हित होते हैं।</li>
        <li>जल संसाधन प्रबंधन में मदद करता है।</li>
        <li>जलवायु परिवर्तन की निगरानी के लिए आवश्यक है।</li>
        <li>मानव स्वास्थ्य पर असर डालता है।</li>
        <li>कृषि उत्पादकता प्रभावित होती है।</li>
        <li>शहरी योजना और संरचना की तैयारी में सहायक है।</li>
      </ul>
    </div>

  </div>



</div>

</Grid>
</div>

