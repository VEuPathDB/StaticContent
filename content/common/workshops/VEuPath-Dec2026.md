---
layout: plain
title: VEuPathDB Workshops
permalink: /workshopDec2026
tags: [workshop-exercise]
---
<style>
  h1 {
    font-size: 2.5em;
  }
  div.contents {
    margin-left: 1em;
    margin-bottom: 3em;
  }
  
  div.workshop {
    margin: 2em 1em;
  }

div.static-content details summary, details ul {
  margin-top: 1esm;
}
div.static-content details summary {
  font-size: 150%;
  color: #069;
}
details p, details table {
  margin-left: 2em;
}
details table {
  margin-right: 6em;
}

table {
  margin-top: 1em;
  border-collapse: collapse;
}
/*
table, th, td {
  border: 1px solid black;
  padding: 0.5em;
}
*/
tr.break td {
  background-color: #DCDCDC;
}

/* Schedule tables: force every day's table to the same full width
   with fixed column proportions, so the header rules line up. */
details table.hor-minimalist-a {
  display: table !important;
  table-layout: fixed;
  box-sizing: border-box;
  width: calc(100% - 4em);
  margin-left: 2em;
  margin-right: 2em;
}
table.hor-minimalist-a {
  text-align: left;
}
/* Day heading row (e.g. "Tuesday, 8 December 2026") */
table.hor-minimalist-a th.break {
  font-size: 125%;
  color: #069;
  border-bottom: 2px solid #6678b1;
}
/* Embedded YouTube players */
.yt-embed {
  position: relative;
  width: 100%;
  max-width: 320px;
  aspect-ratio: 16 / 9;
  margin-top: 0.25em;
}
.yt-embed iframe {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  border: 0;
  border-radius: 6px;
}
.yt-caption {
  display: block;
  font-size: 90%;
  margin-top: 0.3em;
}
table.hor-minimalist-a th {
  font-size: 110%;
  font-weight: 400;
  color: #039;
  border-top: 0;
  border-bottom: 2px solid #6678b1;
  padding: 0.5em;
  text-align: left;
}
table.hor-minimalist-a tr {
  border-bottom: 1px solid #ddd;
}
table.hor-minimalist-a tr:hover td {
  color: #039; 
}
table.hor-minimalist-a tr.other td {
  background-color: #fafafa;         
}
table.hor-minimalist-a tbody {
  display: table-row-group;
  vertical-align: middle;
  border-color: inherit;
}
table.hor-minimalist-a td {
  color: #669; 
  padding: 0.5em 0.5em 0.5em;
  vertical-align: middle;
}
table.hor-minimalist-a tfoot {
  font-size: 90%;
}
table.hor-minimalist-a tfoot tr {
  border:0;
}
th.time {
  width: 20%;
}
th.event {
  width: 40%;
}
th.recording {
  width: 40%;
}
div.centered-title {
    border: 1px solid black;
    border-radius: 1em;
    text-align: left;
    margin-left: 8em;
    margin-right: 8em;
    background: #F8F8F8;
    padding-left: 3em;
    padding-right: 3em;
}
div.instructor-table {
       text-align : left;
       padding-left: 5px;
       padding-right: 5px;
       padding-top: 5px;
       padding-bottom: 5px;
}
</style>

<p><a href="/">Home</a> >> Help >> 
   <a href="/a/app/static-content/landing.html">Learn how to use VEuPathDB</a> >> 
   <a href="/a/app/static-content/workshops.html">Workshops</a></p>

<h1>VEuPathDB Virtual Workshop, December 8-11, 2026</h1>
<div class="static-content">


  <div class="centered-title">
     <!--<h4><a href="https://upenn.co1.qualtrics.com/jfe/form/SV_0SXPKVhX54zRwi2" target="_blank">Register here</a> by Friday, December 4, 2026. Once registration closes, participants will receive an email with zoom details.</h4>
     <h4>Workshop times: 10 AM - 1 PM (EST) daily- <a href="https://dateful.com/time-zone-converter" target="_blank">https://dateful.com/time-zone-converter</a></h4>-->
     <h4>Registration for this workshop is closed. If you missed the registration deadline, please stay tuned for more virtual workshops coming soon. Materials from this workshop will be available to the VEuPathDB community for asynchronous learning after the workshop ends.</h4>
      <!--<h4>All materials from this workshop are now available to the VEuPathDB community for asynchronous learning. Please see the right-most column of the <a href="#Schedule">schedule</a> below for links to PDF exercises and lecture recordings.</h4>-->
      <img style="width: 45em; margin-top: 0.5em; display: block; margin-left: auto; margin-right: auto; border:1px solid #000000" src="{{ "/assets/images/workshops/workshop_2026.png" | absolute_url }}" alt="2026VEuPathDBworkshop"/>
  </div>


<div class="contents">

  <div class="anchor"><a name="FungiDB-ACE-2023"></a></div>
  <div class="workshop">
  
  <h2>About the workshop</h2>
  <p>In this workshop, instructors will introduce and demonstrate the powerful tools and features of VEuPathDB to support hypothesis-driven research. Brief lectures will lead into hands-on exercises conducted through informal Zoom sessions that encourage discussion and interaction. The goal is for participants to gain a clear understanding of the extensive data available, and learn how to navigate and utilize VEuPathDB resources for data mining, exploration, and analysis. VEuPathDB workshop exercises are easily transferable across all component sites, including AmoebaDB, CryptoDB, FungiDB, GiardiaDB, HostDB, MicrosporidiaDB, PiroplasmaDB, PlasmoDB, ToxoDB, TrichDB, TriTrypDB, and VectorBase. If you have any further questions about the workshop content, please <a href="https://veupathdb.org/veupathdb/app/contact-us">contact us</a>.</p>

  <p>Expected learning objectives:</p>
    <ul>
      <li><b>Site search</b>: Use keywords to locate VEuPathDB records, filter and explore results, and export them into strategies.</li>
      <li><b>Gene pages</b>: Familiarize yourself with the available data and tools, navigate within the gene page, and access dynamic visualizations through the genome browser JBrowse.</li>
      <li><b>Searches and strategies</b>: Explore datasets with over 100 pre-configured searches and combine results to create multi-step strategies.</li>
        <ul>
          <li>RNAseq: Use differential expression, fold change, and percentile searches to examine gene expression.</li>
          <li>AI expression summaries: Learn about our beta AI tool that analyzes and summarizes transcriptomics data.</li>
          <li>Proteomics data searches: Use mass spectrometry data to identify genes based on expression evidence.</li>
        </ul>
      <li><b>Genome browser</b>: Navigate menu options, add and customize data tracks, interpret RNA-seq data, and evaluate gene models.</li>
      <li><b>Gene Ontology (GO) enrichment</b>: Perform and analyze a GO enrichment analysis.</li>
      <li><b>New this year! Upload your own data</b>: Learn how to upload and install RNA-Seq and phenotype data.</li>
    </ul>
<br><br>

  <h2>Computer and internet access</h2>
 We recommend using a laptop or desktop computer with Zoom installed and a Wi-Fi or wired internet connection. While Zoom can run on cell phones, they aren’t sufficient for completing the hands-on exercises.
  <br><br>

  <h2>Cost and fees</h2>
  The workshop is FREE and open to everyone. Feel free to share the workshop information and registration details with your colleagues.
  <br><br>

  <h2>Instructors</h2>

<div class="instructor-table">
  <table>
    <thead>
      <tr>
        <th>Instructor</th>
        <th>Institution</th>
        <th>Workshop Breakout Room #</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Omar S. Harb, PhD</td>
        <td>University of Pennsylvania, USA</td>
        <td style="text-align: center;">Room 1</td>
      </tr>
      <tr>
        <td>David Roos, PhD</td>
        <td>University of Pennsylvania, USA</td>
        <td style="text-align: center;">Room 2</td>
      </tr>
      <tr>
        <td>Stuart Brown, PhD</td>
        <td>University of Pennsylvania, USA</td>
        <td style="text-align: center;">Room 3</td>
      </tr>
      <tr>
        <td>Ulrike Boehme, PhD</td>
        <td>University of Liverpool, UK</td>
        <td style="text-align: center;">Room 4</td>
      </tr>
      <tr>
        <td>Nupur Kittur, PhD</td>
        <td>University of Georgia, USA</td>
        <td style="text-align: center;">Room 5</td>
      </tr>
      <tr>
        <td>Evelina Basenko, PhD</td>
        <td>University of Liverpool, UK</td>
        <td style="text-align: center;">Room 6</td>
      </tr>
      <tr>
        <td>Kathryn Crouch, PhD</td>
        <td>University of Glasgow, UK</td>
        <td style="text-align: center;">Room 7</td>
      </tr>
      <tr>
        <td>Danica Helb, PhD</td>
        <td>University of Pennsylvania, USA</td>
        <td style="text-align: center;">Room 8</td>
      </tr>
    </tbody>
  </table>
</div>

<br>
  <div class="anchor"><a name="Schedule"></a></div>
  <details open>
    <summary><b>Schedule</b> </summary>
    <p> Zoom channel will open 5 min prior to the workshop start and will remain open for 30 min after the workshop ends each day for any additional questions from the participants. We are happy to use the optional discussion time at the end of the day to discuss any topics of interest, including further background information related to that day’s exercises, questions about using VEuPathDB to address user-specific research challenges, questions about the financial status and future of VEuPathDB and other database resources, etc. We are also happy to extend this discussion period beyond 30 min if needed.</p> 
    <br>
    <table class="hor-minimalist-a" style="width: 100%; table-layout: fixed; border-collapse: collapse; text-align: left;">
        <thead>
          <tr>
            <th colspan="3" class="break" style="font-size: 125%; color: #069; border-bottom: 2px solid #6678b1; padding: 0.5em; text-align: left;"><b>Tuesday, 8 December 2026</b></th>
          </tr>
          <tr>
            <th class="time" style="width: 20%; border-bottom: 2px solid #6678b1; padding: 0.5em; text-align: left; color: #039; font-weight: 400;">Time (US Eastern)</th>
            <th class="event" style="width: 40%; border-bottom: 2px solid #6678b1; padding: 0.5em; text-align: left; color: #039; font-weight: 400;">Topic </th>
            <th class="recording" style="width: 40%; border-bottom: 2px solid #6678b1; padding: 0.5em; text-align: left; color: #039; font-weight: 400;">Lecture recording or Exercise PDF</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>10:00 - 10:10 AM</td>
            <td>Welcome &amp; Workshop Overview</td>
            <td><a href="https://youtu.be/-fmNSV_hqpA" target="_blank" title="Watch on YouTube" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069; color: #fff; font-size: 0.9em; line-height: 1;"><span style="margin-left: 0.15em;">&#9654;</span></span><span>Workshop Overview</span></a></td>
          </tr>
          <tr>
            <td>10:10 - 10:45 AM</td>
            <td>Introduction to VEuPathDB resources</td>
            <td><a href="https://youtu.be/nWRv49s8BRo" target="_blank" title="Watch on YouTube" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069; color: #fff; font-size: 0.9em; line-height: 1;"><span style="margin-left: 0.15em;">&#9654;</span></span><span>Intro to VEuPathDB</span></a></td>
          </tr>
          <tr>
            <td>10:45 - 11:30 AM</td>
            <td>Breakout session- Site Search and Gene Pages</td>
            <td><a target="_blank" href="{{'/documents/2026Virtual/SiteSearch_2026.pdf' | absolute_url}}" title="Open PDF" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none; margin: 0.15em 0;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069;"><span style="display: block; width: 10px; height: 13px; border-radius: 1.5px; background: linear-gradient(#069,#069) 2px 3px/6px 1px no-repeat, linear-gradient(#069,#069) 2px 6px/6px 1px no-repeat, linear-gradient(#069,#069) 2px 9px/4px 1px no-repeat, #fff;"></span></span><span>Exercise: Site Search</span></a><br>
              <a target="_blank" href="{{'/documents/2026Virtual/GenePage_2026.pdf' | absolute_url}}" title="Open PDF" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none; margin: 0.15em 0;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069;"><span style="display: block; width: 10px; height: 13px; border-radius: 1.5px; background: linear-gradient(#069,#069) 2px 3px/6px 1px no-repeat, linear-gradient(#069,#069) 2px 6px/6px 1px no-repeat, linear-gradient(#069,#069) 2px 9px/4px 1px no-repeat, #fff;"></span></span><span>Exercise: Gene Page</span></a></td>
          </tr>
          <tr>
            <td>11:30 - 11:50 AM</td>
            <td>*** BREAK ***</td>
            <td></td>
          </tr>
          <tr>
            <td>11:50 AM - 12:05 PM</td>
            <td>Introduction to search strategies</td>
            <td><a href="https://youtu.be/UFPQl97B6eE" target="_blank" title="Watch on YouTube" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069; color: #fff; font-size: 0.9em; line-height: 1;"><span style="margin-left: 0.15em;">&#9654;</span></span><span>Intro to Search Strategies</span></a></td>
          </tr>
          <tr>
            <td>12:05 - 12:55 PM</td>
            <td>Breakout session- Search strategies</td>
            <td><a target="_blank" href="{{'/documents/2026Virtual/SearchStrategies_2026.pdf' | absolute_url}}" title="Open PDF" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none; margin: 0.15em 0;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069;"><span style="display: block; width: 10px; height: 13px; border-radius: 1.5px; background: linear-gradient(#069,#069) 2px 3px/6px 1px no-repeat, linear-gradient(#069,#069) 2px 6px/6px 1px no-repeat, linear-gradient(#069,#069) 2px 9px/4px 1px no-repeat, #fff;"></span></span><span>Exercise: Search Strategies</span></a></td>
          </tr>
          <tr>
            <td>12:55 - 1:00 PM</td>
            <td>Summary of day 1</td>
            <td><a href="https://youtu.be/qbJDEo_GklA" target="_blank" title="Watch on YouTube" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069; color: #fff; font-size: 0.9em; line-height: 1;"><span style="margin-left: 0.15em;">&#9654;</span></span><span>Day 1 Summary</span></a></td>
          </tr>
          <tr>
            <td>1:00 - 1:30 PM</td>
            <td>Discussion, Q&amp;A (optional)</td>
            <td></td>
          </tr>
        </tbody>
      </table>
      <br>
      <br>       
      <table class="hor-minimalist-a" style="width: 100%; table-layout: fixed; border-collapse: collapse; text-align: left;">
        <thead>
          <tr>
            <th colspan="3" class="break" style="font-size: 125%; color: #069; border-bottom: 2px solid #6678b1; padding: 0.5em; text-align: left;"><b>Wednesday, 9 December 2026</b></th>
          </tr>
          <tr>
            <th class="time" style="width: 20%; border-bottom: 2px solid #6678b1; padding: 0.5em; text-align: left; color: #039; font-weight: 400;">Time (US Eastern)</th>
            <th class="event" style="width: 40%; border-bottom: 2px solid #6678b1; padding: 0.5em; text-align: left; color: #039; font-weight: 400;">Topic </th>
            <th class="recording" style="width: 40%; border-bottom: 2px solid #6678b1; padding: 0.5em; text-align: left; color: #039; font-weight: 400;">Lecture recording or Exercise PDF</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>10:00 - 10:10 AM</td>
            <td>Introduction to the genome browser</td>
            <td><a href="https://youtu.be/nELH1kRxQAw" target="_blank" title="Watch on YouTube" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069; color: #fff; font-size: 0.9em; line-height: 1;"><span style="margin-left: 0.15em;">&#9654;</span></span><span>Introduction to the genome browser</span></a></td>
          </tr>
          <tr>
            <td>10:10 - 10:45 AM</td>
            <td>Breakout session- Genome browser basics</td>
          <td><a target="_blank" href="{{'/documents/2026Virtual/Genome_browser_basics_2026.pdf' | absolute_url}}" title="Open PDF" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none; margin: 0.15em 0;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069;"><span style="display: block; width: 10px; height: 13px; border-radius: 1.5px; background: linear-gradient(#069,#069) 2px 3px/6px 1px no-repeat, linear-gradient(#069,#069) 2px 6px/6px 1px no-repeat, linear-gradient(#069,#069) 2px 9px/4px 1px no-repeat, #fff;"></span></span><span>Exercise: Genome Browser Basics</span></a>
          </td>
          </tr>
          <tr>
            <td>10:45 - 11:00 AM</td>
            <td>Exploring gene models</td>
            <td><a href="https://youtu.be/6Y7VIXGQxvo" target="_blank" title="Watch on YouTube" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069; color: #fff; font-size: 0.9em; line-height: 1;"><span style="margin-left: 0.15em;">&#9654;</span></span><span>Assessing gene models part 1</span></a></td>
          </tr>
          <tr>
            <td>11:00 - 11:20 AM</td>
            <td>*** BREAK ***</td>
            <td></td>
          </tr>
          <tr>
            <td>11:20 AM - 12:10 PM</td>
            <td>Breakout session- Exploring gene models</td>
            <td><a target="_blank" href="{{'/documents/2026Virtual/Explore_gene_models_2026.pdf' | absolute_url}}" title="Open PDF" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none; margin: 0.15em 0;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069;"><span style="display: block; width: 10px; height: 13px; border-radius: 1.5px; background: linear-gradient(#069,#069) 2px 3px/6px 1px no-repeat, linear-gradient(#069,#069) 2px 6px/6px 1px no-repeat, linear-gradient(#069,#069) 2px 9px/4px 1px no-repeat, #fff;"></span></span><span>Exercise: Exploring gene models</span></a></td>
          </tr>
          <tr>
            <td>12:10 - 12:40 PM</td>
            <td>Discussion of gene model exploration</td>
            <td><a href="https://youtu.be/KuX1jyFeeJ8" target="_blank" title="Watch on YouTube" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069; color: #fff; font-size: 0.9em; line-height: 1;"><span style="margin-left: 0.15em;">&#9654;</span></span><span>Assessing gene models part 2</span></a></td>
          </tr>
          <tr>
            <td>12:40 - 12:55 PM</td>
            <td>Downloading data from VEuPathDB</td>
            <td><a href="https://youtu.be/vfGLK3YftpA" target="_blank" title="Watch on YouTube" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069; color: #fff; font-size: 0.9em; line-height: 1;"><span style="margin-left: 0.15em;">&#9654;</span></span><span>Downloading data from VEuPathDB</span></a></td>
          </tr>
          <tr>
            <td>12:55 - 1:00 PM</td>
            <td>Summary of day 2</td>
            <td><a href="https://youtu.be/rgKhJe0uOQM" target="_blank" title="Watch on YouTube" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069; color: #fff; font-size: 0.9em; line-height: 1;"><span style="margin-left: 0.15em;">&#9654;</span></span><span>Day 2 summary and wrap-up</span></a></td>
          </tr>
          <tr>
            <td>1:00 - 1:30 PM</td>
            <td>Discussion, Q&amp;A (optional)</td>
            <td></td>
          </tr>
        </tbody>
      </table>
      <br>
      <br>
      <table class="hor-minimalist-a" style="width: 100%; table-layout: fixed; border-collapse: collapse; text-align: left;">
        <thead>
          <tr>
            <th colspan="3" class="break" style="font-size: 125%; color: #069; border-bottom: 2px solid #6678b1; padding: 0.5em; text-align: left;"><b>Thursday, 10 December 2026</b></th>
          </tr>
          <tr>
            <th class="time" style="width: 20%; border-bottom: 2px solid #6678b1; padding: 0.5em; text-align: left; color: #039; font-weight: 400;">Time (US Eastern)</th>
            <th class="event" style="width: 40%; border-bottom: 2px solid #6678b1; padding: 0.5em; text-align: left; color: #039; font-weight: 400;">Topic </th>
            <th class="recording" style="width: 40%; border-bottom: 2px solid #6678b1; padding: 0.5em; text-align: left; color: #039; font-weight: 400;">Lecture recording or Exercise PDF</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>10:00 - 10:15 AM</td>
            <td>Introduction to Transcriptomics and Proteomics data</td>
            <td><a href="https://youtu.be/LmzM5ouK8J0" target="_blank" title="Watch on YouTube" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069; color: #fff; font-size: 0.9em; line-height: 1;"><span style="margin-left: 0.15em;">&#9654;</span></span><span>Introduction to Transcriptomics and Proteomics data</span></a></td>
          </tr>
          <tr>
            <td>10:15 - 10:45 AM</td>
            <td>Breakout session- Gene Expression Searches</td>
            <td><a target="_blank" href="{{'/documents/2026Virtual/Transcriptomics_2026.pdf' | absolute_url}}" title="Open PDF" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none; margin: 0.15em 0;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069;"><span style="display: block; width: 10px; height: 13px; border-radius: 1.5px; background: linear-gradient(#069,#069) 2px 3px/6px 1px no-repeat, linear-gradient(#069,#069) 2px 6px/6px 1px no-repeat, linear-gradient(#069,#069) 2px 9px/4px 1px no-repeat, #fff;"></span></span><span>Exercise: Transcriptomics</span></a><br>
            <a target="_blank" href="{{'/documents/2026Virtual/Proteomics_2026.pdf' | absolute_url}}" title="Open PDF" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none; margin: 0.15em 0;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069;"><span style="display: block; width: 10px; height: 13px; border-radius: 1.5px; background: linear-gradient(#069,#069) 2px 3px/6px 1px no-repeat, linear-gradient(#069,#069) 2px 6px/6px 1px no-repeat, linear-gradient(#069,#069) 2px 9px/4px 1px no-repeat, #fff;"></span></span><span>Exercise: Proteomics</span></a><br>
            <a target="_blank" href="{{'/documents/2026Virtual/GO_Enrichment_2026.pdf' | absolute_url}}" title="Open PDF" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none; margin: 0.15em 0;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069;"><span style="display: block; width: 10px; height: 13px; border-radius: 1.5px; background: linear-gradient(#069,#069) 2px 3px/6px 1px no-repeat, linear-gradient(#069,#069) 2px 6px/6px 1px no-repeat, linear-gradient(#069,#069) 2px 9px/4px 1px no-repeat, #fff;"></span></span><span>Exercise: GO Enrichment</span></a><br><br></td>
          </tr>
          <tr>
            <td>10:45 - 10:55 AM</td>
            <td>*** BREAK ***</td>
            <td></td>
          </tr>
          <tr>
            <td>10:55 - 11:10 AM</td>
            <td>Introduction to Single Cell RNAseq analysis (scRNA-Seq)</td>
            <td><a href="https://youtu.be/HO3hC36O0gM" target="_blank" title="Watch on YouTube" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069; color: #fff; font-size: 0.9em; line-height: 1;"><span style="margin-left: 0.15em;">&#9654;</span></span><span>Introduction to Single Cell RNAseq analysis (scRNA-Seq)</span></a></td>
          </tr>
          <tr>
            <td>11:10 - 11:35 AM</td>
            <td>Breakout session- scRNA-Seq</td>
            <td><a target="_blank" href="{{'/documents/2026Virtual/scRNAseq_2026.pdf' | absolute_url}}" title="Open PDF" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none; margin: 0.15em 0;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069;"><span style="display: block; width: 10px; height: 13px; border-radius: 1.5px; background: linear-gradient(#069,#069) 2px 3px/6px 1px no-repeat, linear-gradient(#069,#069) 2px 6px/6px 1px no-repeat, linear-gradient(#069,#069) 2px 9px/4px 1px no-repeat, #fff;"></span></span><span>Exercise: Single-Cell RNA-seq</span></a></td>
          </tr>
          <tr>
            <td>11:35 - 11:45 AM</td>
            <td>*** BREAK ***</td>
            <td></td>
          </tr>
          <tr>
            <td>11:45 AM - 12:15 PM</td>
            <td>Lecture- Orthology &amp; Cross-species Functional Inference</td>
            <td><a href="https://youtu.be/Z-oB_3ANISg" target="_blank" title="Watch on YouTube" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069; color: #fff; font-size: 0.9em; line-height: 1;"><span style="margin-left: 0.15em;">&#9654;</span></span><span>Orthology & Cross-species Functional Inference</span></a></td>
          </tr>
          <tr>
            <td>12:15 - 12:55 PM</td>
            <td>Breakout session- Orthology</td>
            <td><a target="_blank" href="{{'/documents/2026Virtual/Orthology_OrthoMCL_2026.pdf' | absolute_url}}" title="Open PDF" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none; margin: 0.15em 0;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069;"><span style="display: block; width: 10px; height: 13px; border-radius: 1.5px; background: linear-gradient(#069,#069) 2px 3px/6px 1px no-repeat, linear-gradient(#069,#069) 2px 6px/6px 1px no-repeat, linear-gradient(#069,#069) 2px 9px/4px 1px no-repeat, #fff;"></span></span><span>Exercise: OrthoMCL</span></a><br>
            <a target="_blank" href="{{'/documents/2026Virtual/Orthology_phyletic_2026.pdf' | absolute_url}}" title="Open PDF" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none; margin: 0.15em 0;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069;"><span style="display: block; width: 10px; height: 13px; border-radius: 1.5px; background: linear-gradient(#069,#069) 2px 3px/6px 1px no-repeat, linear-gradient(#069,#069) 2px 6px/6px 1px no-repeat, linear-gradient(#069,#069) 2px 9px/4px 1px no-repeat, #fff;"></span></span><span>Exercise: Phyletic Patterns</span></a><br></td>
          </tr>
          <tr>
            <td>12:55 - 1:00 PM</td>
            <td>Summary of day 3</td>
            <td><a href="https://youtu.be/QqDjCnkednM" target="_blank" title="Watch on YouTube" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069; color: #fff; font-size: 0.9em; line-height: 1;"><span style="margin-left: 0.15em;">&#9654;</span></span><span>Day 3 summary and wrap-up</span></a></td>
          </tr>
          <tr>
            <td>1:00 - 1:30 PM</td>
            <td>Discussion, Q&amp;A (optional)</td>
            <td></td>
          </tr>
        </tbody>
      </table>
      <br>
      <br>
      <table class="hor-minimalist-a" style="width: 100%; table-layout: fixed; border-collapse: collapse; text-align: left;">
        <thead>
          <tr>
            <th colspan="3" class="break" style="font-size: 125%; color: #069; border-bottom: 2px solid #6678b1; padding: 0.5em; text-align: left;"><b>Friday, 11 December 2026</b></th>
          </tr>
          <tr>
            <th class="time" style="width: 20%; border-bottom: 2px solid #6678b1; padding: 0.5em; text-align: left; color: #039; font-weight: 400;">Time (US Eastern)</th>
            <th class="event" style="width: 40%; border-bottom: 2px solid #6678b1; padding: 0.5em; text-align: left; color: #039; font-weight: 400;">Topic </th>
            <th class="recording" style="width: 40%; border-bottom: 2px solid #6678b1; padding: 0.5em; text-align: left; color: #039; font-weight: 400;">Lecture recording or Exercise PDF</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>10:00 - 10:15 AM</td>
            <td>Introduction to User-Uploaded Datasets</td>
            <td><a href="https://youtu.be/78_T5We0yc4" target="_blank" title="Watch on YouTube" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069; color: #fff; font-size: 0.9em; line-height: 1;"><span style="margin-left: 0.15em;">&#9654;</span></span><span>Introduction to User Uploaded Datasets</span></a></td>
          </tr>
          <tr>
            <td>10:15 - 10:50 AM</td>
            <td>Breakout session- Uploading phenotype data</td>
          <td><a target="_blank" href="{{'/documents/2026Virtual/Exercise_DIY_Phenotype_2026.pdf' | absolute_url}}" title="Open PDF" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none; margin: 0.15em 0;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069;"><span style="display: block; width: 10px; height: 13px; border-radius: 1.5px; background: linear-gradient(#069,#069) 2px 3px/6px 1px no-repeat, linear-gradient(#069,#069) 2px 6px/6px 1px no-repeat, linear-gradient(#069,#069) 2px 9px/4px 1px no-repeat, #fff;"></span></span><span>Exercise: Uploading Phenotype Data</span></a><br>
          <a href="https://youtu.be/rKbl2S9BknA" target="_blank" title="Watch on YouTube" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069; color: #fff; font-size: 0.9em; line-height: 1;"><span style="margin-left: 0.15em;">&#9654;</span></span><span>Uploading phenotype data discussion</span></a></td>
          </tr>
          <tr>
            <td>10:50 - 11:00 AM</td>
            <td>*** BREAK ***</td>
            <td></td>
          </tr>
          <tr>
            <td>11:00 - 11:15 AM</td>
            <td>Introduction to RNA-seq data upload</td>
            <td><a href="https://youtu.be/x5JWallqGxA" target="_blank" title="Watch on YouTube" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069; color: #fff; font-size: 0.9em; line-height: 1;"><span style="margin-left: 0.15em;">&#9654;</span></span><span>Introduction to RNA seq data upload</span></a></td>
          </tr>
          <tr>
            <td>11:15 AM - 12:00 PM</td>
            <td>Breakout session- Uploading RNA-seq raw counts data</td>
            <td><a target="_blank" href="{{'/documents/2026Virtual/Exercise_DIY_RNA-seq_raw_2026.pdf' | absolute_url}}" title="Open PDF" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none; margin: 0.15em 0;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069;"><span style="display: block; width: 10px; height: 13px; border-radius: 1.5px; background: linear-gradient(#069,#069) 2px 3px/6px 1px no-repeat, linear-gradient(#069,#069) 2px 6px/6px 1px no-repeat, linear-gradient(#069,#069) 2px 9px/4px 1px no-repeat, #fff;"></span></span><span>Exercise: Uploading RNA-seq Raw Counts Data</span></a></td>
          </tr>
          <tr>
            <td>12:00 - 12:10 PM</td>
            <td>*** BREAK ***</td>
            <td></td>
          </tr>
          <tr>
            <td>12:10 - 12:45 PM</td>
            <td>Breakout session- Exploring data tables</td>
            <td><a target="_blank" href="{{'/documents/2026Virtual/Exercise_Data_Table_2026.pdf' | absolute_url}}" title="Open PDF" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none; margin: 0.15em 0;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069;"><span style="display: block; width: 10px; height: 13px; border-radius: 1.5px; background: linear-gradient(#069,#069) 2px 3px/6px 1px no-repeat, linear-gradient(#069,#069) 2px 6px/6px 1px no-repeat, linear-gradient(#069,#069) 2px 9px/4px 1px no-repeat, #fff;"></span></span><span>Exercise: Exploring Data Tables</span></a><br>
            <a href="https://youtu.be/LRjqHcUgjTo" target="_blank" title="Watch on YouTube" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069; color: #fff; font-size: 0.9em; line-height: 1;"><span style="margin-left: 0.15em;">&#9654;</span></span><span>DataExplorer demo</span></a></td>
          </tr>
          <tr>
            <td>12:45 - 12:50 PM</td>
            <td>Summary of day 4</td>
            <td><a href="https://youtu.be/hCwV6_iKk8Y" target="_blank" title="Watch on YouTube" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069; color: #fff; font-size: 0.9em; line-height: 1;"><span style="margin-left: 0.15em;">&#9654;</span></span><span>Day 4 summary</span></a></td>
          </tr>
          <tr>
            <td>12:50 - 1:00 PM</td>
            <td>Concluding remarks</td>
            <td><a href="https://youtu.be/fMz1eEVR3Yw" target="_blank" title="Watch on YouTube" style="display: inline-flex; align-items: center; gap: 0.5em; text-decoration: none;"><span style="display: inline-flex; align-items: center; justify-content: center; flex: none; width: 1.8em; height: 1.8em; border-radius: 50%; background: #069; color: #fff; font-size: 0.9em; line-height: 1;"><span style="margin-left: 0.15em;">&#9654;</span></span><span>Workshop conclusions and wrap up</span></a></td>
          </tr>
          <tr>
            <td>1:00 - 1:30 PM</td>
            <td>Discussion, Q&amp;A (optional)</td>
            <td></td>
          </tr>
        </tbody>
      </table>
      </details>
      
  <h2>Questions</h2>
  Please direct questions and feedback to <a href="https://veupathdb.org/veupathdb/app/contact-us">help@veupathdb.org</a>
  <br><br>

  <h2>More about VEuPathDB</h2>
  We invite you to read our most recent resource paper: Aurrecoechea <i>et al.</i>, <b>VEuPathDB: 2026 update on data, tools, and infrastructure for eukaryotic pathogens, vectors, and hosts</b>, <i>Nucleic Acids Research</i>, 2026; <a href="https://doi.org/10.1093/nar/gkag1245">https://doi.org/10.1093/nar/gkag1245</a> and to explore our video resources on the <a href="https://www.youtube.com/user/EuPathDB" target="_blank">YouTube Channel</a> and our library of <a href="https://veupathdb.org/veupathdb/app/static-content/landing.html" target="_blank">recorded webinars and workshops</a>. Our aim is to foster an ongoing, productive dialogue with you to find more efficient ways to support your research goals. Whether or not you attend the workshop, please feel free to reach out with questions, feature suggestions, or new data at <a href="https://veupathdb.org/veupathdb/app/contact-us">help@veupathdb.org</a>.  
  <br><br>
    
 </div>  <!-- class workshop -->
 </div> <!-- class contents -->
 </div>  <!-- class static-content -->


