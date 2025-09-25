---
title:  Telangana Temperature Data known Unknowns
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

```sql barchart
select  case when extract(month from "date":: date) in (12,1,2) then 'winter'
when extract(month from "date"::date) in (3,4,5) then 'summer'
when extract(month from "date"::date) in (6,7,8)  then 'autumn'
when extract(month from "date"::date) in (9,10,11) then 'spring'
end as season, 
'temp_min' as tmin,sum(temp_min) as tmax
from temparature_data.temparature
where district  = '${inputs.district.value}'
group by 1
union
select  case when extract(month from "date":: date) in (12,1,2) then 'winter'
when extract(month from "date"::date) in (3,4,5) then 'summer'
when extract(month from "date"::date) in (6,7,8)  then 'autumn'
when extract(month from "date"::date) in (9,10,11) then 'spring'
end as season, 
'temp_max' as tmin,sum(temp_max) as tmax
from temparature_data.temparature
where district  = '${inputs.district.value}'
group by 1
```





```sql linechart
select extract(year from date::date) as year,'temp_min' as max,
sum(temp_min) as tmin
from temparature_data.temparature
where district  = '${inputs.district.value}'
group by 1
union
select extract(year from date::date) as year,'temp_max' as max,
sum(temp_max) as tmin
from temparature_data.temparature
where district  = '${inputs.district.value}'
group by 1
```



```sql map
select d.District,d.Latitude,d.Longitude,
sum(t.temp_min) as tmin 
from temparature_data.temparature t
join map.districts d   ON LOWER(TRIM(t.district)) = LOWER(TRIM(d.District))
group by 1,2,3
```





<style>
.bar-chart-container{
    border-radius: 10px;
    padding: 20px;
    box-shadow: 6px 7px 30px rgba(5, 0, 0, 0.1);
    margin: auto;
    background-color:#D3F1DF;
    margin: 8px;
}

.main-containerf{
  border-radius: 10px;
    padding: 20px;
    box-shadow: 6px 7px 30px rgba(5, 0, 0, 0.1);
    margin: auto;
    background-color:#B3C8CF;
    margin: 8px;

}

.kpi-container2{
    border-radius: 10px;
    padding: 20px;
    box-shadow: 6px 7px 30px rgba(5, 0, 0, 0.1);
    margin: auto;
    text-align:center;
    background-color:#D3F1DF;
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
<h2 style="text-align: center;font-weight:bold; font-size: 25px; margin-bottom: 25px;">Telangana Temperature Known Unknowns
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
<div id="barChartCarousel" class="carousel slide carousel-container bar-chart-container" data-bs-ride="carousel">

  <!-- Indicators -->
  <div class="carousel-indicators mb-3">
    <button type="button" data-bs-target="#barChartCarousel" data-bs-slide-to="0" class="active"></button>
    <button type="button" data-bs-target="#barChartCarousel" data-bs-slide-to="1"></button>
    <button type="button" data-bs-target="#barChartCarousel" data-bs-slide-to="2"></button>
    <button type="button" data-bs-target="#barChartCarousel" data-bs-slide-to="3"></button>
  </div>

  <!-- Slides -->
  <div class="carousel-inner">

    <!-- Slide 1: BarChart -->
    <div class="carousel-item active" id="barchart-container">
      <h2 style="text-align: center; font-weight: bold; font-size: 18px; margin-bottom: 25px;">Temperature by Seasons</h2>
      <BarChart 
        data={barchart}
        x=season
        y=tmax
        labels=true
        series=tmin
        echartsOptions={{ backgroundColor:'transparent' }}
        type=grouped
      />
    </div>

    <!-- Slide 2: English Story -->
    <div class="carousel-item" id="barchart-story">
      <h2 class="text-center font-bold text-lg mb-4">Temperature by Seasons Analysis</h2>
      <ul style="padding-left: 20px;">
        <li>This dataset provides a comprehensive analysis of temperature variations across different seasons in Telangana from 2023 to 2025.</li>
        <li>The data includes both minimum and maximum temperatures recorded daily at various weather stations.</li>
        <li>Winter months (December to February) typically record the lowest temperatures, while summer months (March to May) exhibit the highest temperatures.</li>
        <li>Autumn (June to August) and Spring (September to November) show transitional temperature patterns.</li>
        <li>The data helps in understanding seasonal temperature fluctuations and their impact on agriculture and irrigation.</li>
        <li>By analyzing this dataset, farmers and policymakers can plan for irrigation schedules and crop management.</li>
        <li>Temperature trends indicate climate variations, which are crucial for long-term environmental planning.</li>
        <li>This data is sourced from Telangana State Development Planning Society and is intended for non-commercial use.</li>
        <li>Seasonal temperature analysis helps in predicting weather conditions and managing water resources efficiently.</li>
        <li>Winter temperatures range between 10°C and 20°C, while summer temperatures can exceed 40°C.</li>
        <li>Autumn and Spring temperatures generally range between 20°C and 35°C.</li>
        <li>Data is categorized based on districts and mandals to provide localized insights.</li>
        <li>Climatic trends from this dataset are useful for researchers and environmentalists studying climate change.</li>
        <li>Temperature fluctuations impact not only agriculture but also urban planning and energy consumption.</li>
        <li>The dataset also helps in understanding heatwaves and cold waves affecting different regions.</li>
        <li>Telangana experiences diverse climatic conditions due to its geographical location.</li>
        <li>Comparing seasonal temperatures over time can help in identifying long-term climate trends.</li>
        <li>The dataset is regularly updated to reflect the latest temperature readings from weather stations.</li>
        <li>Access to this information allows the government to plan better for disaster management and emergency response.</li>
      </ul>
    </div>

    <!-- Slide 3: Telugu Story -->
    <div class="carousel-item" id="barchart-story-telugu">
      <h2 class="text-center font-bold text-lg mb-4">ఋతువుల వారీగా ఉష్ణోగ్రత విశ్లేషణ</h2>
      <ul style="padding-left: 20px;">
        <li>ఈ డేటాసెట్ 2023 నుండి 2025 వరకు తెలంగాణలోని వివిధ ఋతువులలో ఉష్ణోగ్రత మార్పులను విశ్లేషిస్తుంది.</li>
        <li>ఈ డేటా రోజువారీగా కనిష్ట మరియు గరిష్ట ఉష్ణోగ్రతలను అందిస్తుంది.</li>
        <li>చలికాలం (డిసెంబర్ నుండి ఫిబ్రవరి) కనిష్ట ఉష్ణోగ్రతలను రికార్డ్ చేస్తుంది.</li>
        <li>గ్రీష్మకాలంలో (మార్చి నుండి మే) అత్యధిక ఉష్ణోగ్రతలు ఉంటాయి.</li>
        <li>వసంత మరియు శరదృతువులు మార్పులను సూచిస్తాయి.</li>
        <li>కార్యాచరణ మరియు వ్యవసాయ నీటిపారుదల కోసం ఈ డేటా ఉపయోగపడుతుంది.</li>
        <li>తీర్మాన క్రమంలో ఈ డేటా ముఖ్యమైనది.</li>
        <li>హెచ్చరికలు మరియు ఎత్తుగడలు రూపొందించడానికి ఈ డేటా ఉపయోగించబడుతుంది.</li>
      </ul>
    </div>

    <!-- Slide 4: Hindi Story -->
    <div class="carousel-item" id="barchart-story-hindi">
      <h2 class="text-center font-bold text-lg mb-4">ऋतुओं के अनुसार तापमान विश्लेषण</h2>
      <ul style="padding-left: 20px;">
        <li>यह डेटा सेट तेलंगाना में 2023 से 2025 तक विभिन्न मौसमों में तापमान के उतार-चढ़ाव का विश्लेषण करता है।</li>
        <li>डेटा न्यूनतम और अधिकतम तापमान को दर्शाता है जो विभिन्न मौसम स्टेशनों में दर्ज किए गए हैं।</li>
        <li>सर्दियों के महीनों (दिसंबर से फरवरी) में सबसे कम तापमान दर्ज किया जाता है।</li>
        <li>गर्मी के मौसम (मार्च से मई) में तापमान 40°C से ऊपर पहुँच सकता है।</li>
        <li>पतझड़ (जून से अगस्त) और वसंत (सितंबर से नवंबर) में सामान्य रूप से तापमान मध्यम रहता है।</li>
        <li>यह डेटा कृषि और सिंचाई योजनाओं के लिए उपयोगी है।</li>
        <li>सरकार आपदा प्रबंधन और आपातकालीन प्रतिक्रिया के लिए इस डेटा का उपयोग कर सकती है।</li>
        <li>मौसमी तापमान विश्लेषण दीर्घकालिक जलवायु परिवर्तनों की पहचान करने में सहायक है।</li>
      </ul>
    </div>

  </div>


</div>




    <Grid cols=2>
   <div id="lineChartCarousel" class="carousel slide carousel-container bar-chart-container" data-bs-ride="carousel">

  <!-- Indicators -->
  <div class="carousel-indicators mb-3">
    <button type="button" data-bs-target="#lineChartCarousel" data-bs-slide-to="0" class="active"></button>
    <button type="button" data-bs-target="#lineChartCarousel" data-bs-slide-to="1"></button>
    <button type="button" data-bs-target="#lineChartCarousel" data-bs-slide-to="2"></button>
    <button type="button" data-bs-target="#lineChartCarousel" data-bs-slide-to="3"></button>
  </div>

  <!-- Slides -->
  <div class="carousel-inner">

    <!-- Slide 1: LineChart -->
    <div class="carousel-item active" id="linechart-container">
      <h2 class="text-center font-bold text-lg mb-4">Month Wise Temperature</h2>
      <LineChart 
        data={linechart}
        x=year
        y=tmin
        echartsOptions={{ backgroundColor:'transparent' }}
        series=max
      />
    </div>

    <!-- Slide 2: English Story -->
    <div class="carousel-item" id="linechart-story">
      <h2 class="text-center font-bold text-lg mb-4">Month Wise Temperature</h2>
      <ul style="padding-left: 20px;">
        <li>This dataset provides insights into the minimum and maximum temperatures recorded across Telangana from 2023 to 2025.</li>
        <li>Data is collected from various weather stations distributed across different districts and mandals.</li>
        <li>Temperature fluctuations impact agriculture, irrigation, and overall climatic conditions.</li>
        <li>Analyzing monthly temperature variations helps in understanding seasonal trends.</li>
        <li>Temperature data assists in planning irrigation schedules and water conservation methods.</li>
        <li>Extreme temperatures can affect crop yields and livestock health.</li>
        <li>District-wise temperature patterns show regional climate variations.</li>
        <li>Long-term temperature trends help policymakers in environmental planning.</li>
        <li>The highest and lowest temperatures recorded in a year can indicate climate change effects.</li>
        <li>Wind speed, humidity, and rainfall data complement temperature analysis.</li>
        <li>Farmers and researchers can use this dataset to optimize agricultural strategies.</li>
        <li>Temperature variations influence electricity consumption patterns.</li>
        <li>Urban heat islands and their impact can be studied using this dataset.</li>
        <li>Comparing current temperature data with historical records helps in predicting future climate trends.</li>
        <li>Temperature monitoring is crucial for public health, especially during heat waves and cold spells.</li>
        <li>The data is valuable for disaster management and preparedness planning.</li>
        <li>Analyzing temperature patterns helps in assessing climate resilience.</li>
        <li>The dataset is open for research and non-commercial use.</li>
        <li>Temperature records are essential for hydro-meteorological studies.</li>
        <li>Accurate data collection and analysis improve weather prediction models.</li>
      </ul>
    </div>

    <!-- Slide 3: Telugu Story -->
    <div class="carousel-item" id="linechart-story-telugu">
      <h2 class="text-center font-bold text-lg mb-4">నెలవారీ ఉష్ణోగ్రతలు</h2>
      <ul style="padding-left: 20px;">
        <li>ఈ డేటాసెట్ 2023 నుండి 2025 వరకు తెలంగాణలో కనీస మరియు గరిష్ట ఉష్ణోగ్రతల గురించి సమాచారం అందిస్తుంది.</li>
        <li>వివిధ జిల్లాలు మరియు మండలాలలో ఉన్న వాతావరణ స్టేషన్ల నుండి డేటా సేకరించబడుతుంది.</li>
        <li>ఉష్ణోగ్రత మార్పులు వ్యవసాయం, సాగు మరియు వాతావరణ పరిస్థితులను ప్రభావితం చేస్తాయి.</li>
        <li>నెలవారీ ఉష్ణోగ్రత మార్పులను విశ్లేషించడం మౌసమి ధోరణులను అర్థం చేసుకోవడానికి సహాయపడుతుంది.</li>
        <li>ఈ డేటా సాగు సమయ పట్టికలు మరియు నీటి సంరక్షణ విధానాలను ప్రణాళిక చేయడానికి సహాయపడుతుంది.</li>
        <li>అత్యధిక ఉష్ణోగ్రతలు పంటల దిగుబడులపై మరియు పశువుల ఆరోగ్యంపై ప్రభావం చూపవచ్చు.</li>
        <li>జిల్లా వారీగా ఉష్ణోగ్రత నమూనాలు ప్రాంతీయ వాతావరణ మార్పులను చూపిస్తాయి.</li>
        <li>దీర్ఘకాలిక ఉష్ణోగ్రత ధోరణులు పర్యావరణ ప్రణాళికలో పాలకులకు సహాయపడతాయి.</li>
        <li>ఒక సంవత్సరంలో నమోదైన అత్యధిక మరియు అత్యల్ప ఉష్ణోగ్రతలు వాతావరణ మార్పులను సూచించవచ్చు.</li>
        <li>గాలి వేగం, తేమ, మరియు వర్షపాతం డేటా ఉష్ణోగ్రత విశ్లేషణకు తోడ్పడతాయి.</li>
        <li>రైతులు మరియు పరిశోధకులు ఈ డాటాసెట్‌ను వ్యవసాయ వ్యూహాలను మెరుగుపరచడానికి ఉపయోగించుకోవచ్చు.</li>
        <li>ఉష్ణోగ్రత మార్పులు విద్యుత్ వినియోగ విధానాలను ప్రభావితం చేస్తాయి.</li>
        <li>పట్టణ తాపం మరియు దాని ప్రభావాన్ని ఈ డాటాసెట్ ద్వారా అధ్యయనం చేయవచ్చు.</li>
        <li>ప్రస్తుత ఉష్ణోగ్రత డేటాను చారిత్రక డేటాతో పోల్చడం భవిష్యత్ వాతావరణ ధోరణులను అంచనా వేయడంలో సహాయపడుతుంది.</li>
        <li>ఉష్ణోగ్రత పర్యవేక్షణ ప్రజారోగ్యానికి ముఖ్యమైనది, ప్రత్యేకించి తీవ్ర తాపాన్ని లేదా చల్లదనాన్ని ఎదుర్కొనేటప్పుడు.</li>
        <li>ఈ డేటా విపత్తు నిర్వహణ మరియు సిద్ధంగా ఉండే ప్రణాళికలకు విలువైనది.</li>
        <li>ఉష్ణోగ్రత నమూనాలను విశ్లేషించడం వాతావరణ ప్రతిఘటనను అంచనా వేయడంలో సహాయపడుతుంది.</li>
        <li>ఈ డాటాసెట్ పరిశోధన మరియు వ్యాపారేతర ఉపయోగానికి అందుబాటులో ఉంది.</li>
        <li>ఖచ్చితమైన డేటా సేకరణ మరియు విశ్లేషణ వాతావరణ అంచనా మోడళ్లను మెరుగుపరుస్తుంది.</li>
      </ul>
    </div>

    <!-- Slide 4: Hindi Story -->
    <div class="carousel-item" id="linechart-story-hindi">
      <h2 class="text-center font-bold text-lg mb-4">मासिक तापमान</h2>
      <ul style="padding-left: 20px;">
        <li>यह डेटासेट 2023 से 2025 तक तेलंगाना में न्यूनतम और अधिकतम तापमान की जानकारी प्रदान करता है।</li>
        <li>डेटा विभिन्न जिलों और मंडलों में स्थित मौसम स्टेशनों से एकत्र किया जाता है।</li>
        <li>तापमान में उतार-चढ़ाव कृषि, सिंचाई और जलवायु स्थितियों को प्रभावित करता है।</li>
        <li>मासिक तापमान में बदलाव का विश्लेषण मौसमी रुझानों को समझने में मदद करता है।</li>
        <li>यह डेटा सिंचाई अनुसूची और जल संरक्षण विधियों की योजना बनाने में सहायता करता है।</li>
      </ul>
    </div>

  </div>


</div>






<div id="pointMapCarousel" class="carousel slide carousel-container bar-chart-container" data-bs-ride="carousel">

  <!-- Indicators -->
  <div class="carousel-indicators mb-3">
    <button type="button" data-bs-target="#pointMapCarousel" data-bs-slide-to="0" class="active"></button>
    <button type="button" data-bs-target="#pointMapCarousel" data-bs-slide-to="1"></button>
    <button type="button" data-bs-target="#pointMapCarousel" data-bs-slide-to="2"></button>
    <button type="button" data-bs-target="#pointMapCarousel" data-bs-slide-to="3"></button>
  </div>

  <!-- Slides -->
  <div class="carousel-inner">

    <!-- Slide 1: PointMap -->
    <div class="carousel-item active" id="piechart-container">
      <h2 class="text-center font-bold text-lg mb-4">Top 5 Areas by Min and Max Temperature</h2>
      <PointMap 
        data={map} 
        lat=Latitude 
        long=Longitude  
        pointName=District
        value=tmin
        height=200
      />
    </div>

    <!-- Slide 2: English Story -->
    <div class="carousel-item" id="piechart-story">
      <h2 class="text-center font-bold text-lg mb-4">Top 5 areas by min and max temperatures</h2>
      <ul style="padding-left: 20px;">
        <li>This dataset provides insights into the temperature variations across Telangana.</li>
        <li>Data includes minimum and maximum temperatures recorded from January 2023 to February 2025.</li>
        <li>Temperature data is collected from various weather stations in the state.</li>
        <li>It helps in understanding climate trends and temperature extremes.</li>
        <li>The data is useful for agriculture, irrigation, and disaster preparedness.</li>
        <li>District-wise mapping enables better regional climate analysis.</li>
        <li>Data is updated periodically to reflect recent observations.</li>
        <li>Temperature trends help predict heatwaves and cold spells.</li>
        <li>Useful for researchers, policymakers, and meteorologists.</li>
        <li>Temperature fluctuations affect crop production and water availability.</li>
        <li>Understanding temperature patterns helps in irrigation planning.</li>
        <li>Climate change effects can be analyzed using this data.</li>
        <li>Temperature data assists in urban planning and infrastructure development.</li>
        <li>Cold weather alerts can be issued based on temperature trends.</li>
        <li>Temperature monitoring is crucial for public health and safety.</li>
        <li>Helps in determining cooling or heating energy requirements.</li>
        <li>Data accuracy is ensured through multiple sources.</li>
        <li>Comparison with historical temperature data allows trend analysis.</li>
        <li>Data is available for both commercial and non-commercial use.</li>
      </ul>
    </div>

    <!-- Slide 3: Telugu Story -->
    <div class="carousel-item" id="piechart-story-telugu">
      <h2 class="text-center font-bold text-lg mb-4">కనిష్ట మరియు గరిష్ట ఉష్ణోగ్రతల ఆధారంగా టాప్ 5 ప్రాంతాలు</h2>
      <ul style="padding-left: 20px;">
        <li>ఈ డేటాసెట్ తెలంగాణలోని ఉష్ణోగ్రత మార్పులను వివరంగా అందిస్తుంది.</li>
        <li>జనవరి 2023 నుండి ఫిబ్రవరి 2025 వరకు కనిష్ట మరియు గరిష్ట ఉష్ణోగ్రతల డేటా అందుబాటులో ఉంది.</li>
        <li>ఉష్ణోగ్రత సమాచారం వివిధ వాతావరణ స్టేషన్ల నుండి సేకరించబడింది.</li>
        <li>ప్రాంతీయ వాతావరణ విశ్లేషణకు జిల్లా-స్థాయి మ్యాపింగ్ సహాయపడుతుంది.</li>
        <li>పర్యావరణ మార్పులను అంచనా వేయడానికి ఈ డేటా ఉపయుక్తంగా ఉంటుంది.</li>
        <li>క్రిషి మరియు నీటి వనరుల నిర్వహణకు ఉష్ణోగ్రతల సమాచారం అవసరం.</li>
        <li>గరిష్ట మరియు కనిష్ట ఉష్ణోగ్రతలు అనేక పరిశోధనలకు ప్రాధాన్యం కలిగిస్తాయి.</li>
        <li>వాతావరణ మార్పుల ప్రభావాలను అర్థం చేసుకోవడానికి సహాయపడుతుంది.</li>
        <li>ప్రాంతానికి అనుగుణంగా నీటి వినియోగం ప్రణాళికాబద్ధంగా తయారు చేయవచ్చు.</li>
        <li>హిస్టారికల్ డేటాతో పోల్చి ఉష్ణోగ్రత ట్రెండ్లను అంచనా వేయవచ్చు.</li>
      </ul>
    </div>

    <!-- Slide 4: Hindi Story -->
    <div class="carousel-item" id="piechart-story-hindi">
      <h2 class="text-center font-bold text-lg mb-4">न्यूनतम और अधिकतम तापमान के आधार पर शीर्ष 5 क्षेत्र</h2>
      <ul style="padding-left: 20px;">
        <li>यह डेटा सेट तेलंगाना में तापमान भिन्नताओं की जानकारी प्रदान करता है।</li>
        <li>जनवरी 2023 से फरवरी 2025 तक न्यूनतम और अधिकतम तापमान डेटा उपलब्ध है।</li>
        <li>तापमान डेटा विभिन्न मौसम स्टेशनों से एकत्र किया गया है।</li>
        <li>यह कृषि, सिंचाई और आपदा प्रबंधन के लिए उपयोगी है।</li>
        <li>तापमान में उतार-चढ़ाव फसल उत्पादन और जल संसाधन प्रबंधन को प्रभावित करता है।</li>
        <li>शहरी योजनाओं और अवसंरचना विकास के लिए उपयोगी डेटा है।</li>
        <li>तापमान परिवर्तन का विश्लेषण करने में मदद करता है।</li>
        <li>यह डेटा वैज्ञानिक अनुसंधान और नीति निर्माण के लिए सहायक है।</li>
        <li>जलवायु परिवर्तन के प्रभावों को समझने में सहायता करता है।</li>
        <li>पिछले तापमान डेटा की तुलना करके प्रवृत्तियों का अध्ययन किया जा सकता है।</li>
      </ul>
    </div>

  </div>

  <!-- Controls -->
  <button class="carousel-control-prev" type="button" data-bs-target="#pointMapCarousel" data-bs-slide="prev">
    <span class="carousel-control-prev-icon" aria-hidden="true"></span>
    <span class="visually-hidden">Previous</span>
  </button>
  <button class="carousel-control-next" type="button" data-bs-target="#pointMapCarousel" data-bs-slide="next">
    <span class="carousel-control-next-icon" aria-hidden="true"></span>
    <span class="visually-hidden">Next</span>
  </button>

</div>

    
</Grid>
</div>




