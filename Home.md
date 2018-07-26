
<?xml version='1.0' encoding='utf-8'?>
<html xmlns="http://www.w3.org/1999/xhtml" lang="de">

<head>
<title>tf_paeser</title>
<script src="tf_parser.js" type="text/javascript"></script>
<style>
h1 {
  font-size: 200%;
  text-align: center;
  margin: 20px;
}
h2 {
  text-align: center;
}
tr {
  margin: 0;
  padding: 0;
}
td {
  margin: 0px;
  padding: 5px;
  border: 1px solid black;
}
</style>
</head>

<body>
<h1>Parse the BHSA-Text-Fabric-Dump into MySQL</h1>
<h2>For a fully structured and fully featured Database of the Biblica Hebraeica Stuttgartensia Amstelodamensis</h2>
<table>
  <tbody>
    <tr><td colspan="4" style="font-size: 120%; font-weight: bold">Sources, Credits, Compliments, Thanks and Blessings:</td></tr>
    <tr>
      <td style="width: 10em; font-weight: bold">Source Text</td>
      <td style="width: 10em">
        <a href="https://www.bibelwissenschaft.de/online-bibeln/biblia-hebraica-stuttgartensia-bhs/lesen-im-bibeltext/">
          <img src="images/marke_bibelwissenschaft_de.png">
        </a>
        </td>
        <td style="width: 15em">Das Wissenschaftliche Portal der Deutschen Bibelgesellschaft Stuttgart</td>
        <td>Biblia Hebraica Stuttgartensia</td>
      </tr>
      <tr>
        <td style="width: 7em; font-weight: bold">Additional Sience</td>
        <td style="background-color: #0089CF">
          <a href="https://research.vu.nl/en/publications/comprises-the-complete-text-of-the-biblia-hebraica-stuttgartensia">
            <img src="images/headerImage.png">
          </a>
        </td>
        <td style="width: 15em">Vrije Universiteit Amsetrdam: Faculty of Religion and Theology</td>
        <td>Comprises the complete text of the Biblia Hebraica Stuttgartensia <br/>Biblia Hebraica Stuttgartensia Amstelodamensis</td>
      </tr>
      <tr>
        <td style="font-weight: bold">Publisher</td>
        <td>
          <a href="http://etcbc.nl">
            <img src="images/ETCBC-logo.png">
          </a>
        </td>
        <td>EEP TALSTRA CENTRE FOR BIBLE AND COMPUTER</td>
        <td>The ETCBC develops and maintains an advanced syntactic database of the Hebrew Bible and researches issues related to Ancient Hebrew, Aramaic, and Syriac syntax and exegesis by applying computational and statistical methods</td>
      </tr>
      <tr>
        <td style="font-weight: bold">Documentation</td>
        <td>
          <a href="https://etcbc.github.io/bhsa/features/hebrew/2017/0_home.html">
            <img src="images/ETCBC-logo.png">
          </a>
        </td>
        <td>BHSA 2017 Features</td>
        <td>Introduction: <br/>This is the key to the meaning of the features of the BHSA dataset</td>
      </tr>
      <tr><td colspan="4" style="font-size: 120%; font-weight: bold">…for some purposes, see also…</td></tr>
      <tr>
        <td style="font-weight: bold">Online Version</td>
        <td style="text-align: center">
          <a href="https://shebanq.ancient-data.org">
            <img src="images/shebanq_logo_small.png" style="width: 3em">
          </a>
        </td>
        <td>SHEBANQ Ancient Data</td>
        <td>System for HEBrew Text: ANnotations for Queries and Markup, an online environment for studying the Hebrew Bible<br/>
          &lt;<span style="color: purple">or</span>
            <span style="color: seagreen">maybe-even</span>=<span style="color: saddlebrown">"<a style="color: saddlebrown" href="https://www.urbandictionary.com/define.php?term=sheba">Sheba</a>&amp;&amp;Banq"</span>&gt;
        </td>
      </tr>
      <tr>
        <td style="font-weight: bold">Local Version</td>
        <td style="text-align: center">
          <a href="https://github.com/Dans-labs/text-fabric">
            <img src="images/tficon-small.png" style="width: 3em">
          </a>
        </td>
        <td>Text-Fabric</td>
        <td>Text-Fabric is several things:
          <ul style="margin: 0">
            <li>a browser for ancient text corpora</li>
            <li>a Python3 package for processing ancient corpora</li>
          </ul>
        </td>
      </tr>
    </tbody>
  </table>

  <h2 style="margin-top: 2em">Background and Motivation</h2>
    <p>
      The entire engagement for an open Bible science is what I really need, and I think, almost all believers need.
      It is bound to a portion of courage, for terminating the area of: "…you can't know this, and you can't understand that…".
      We are living in a permanent spiritual war about 'interpretation-majesty', and who is on what side, has nothing to do with any labels or organisations.
      Whether inside or outside of the Bible and its community, the simple 'dealing with transparency' is showing right clear, who may belong to the modern day's 'embodiment of the truth', and who maybe not.
    </p>
    <p>
      I do highly respect the online UI of SHEBANQ, its advanced functionality witnesses of professionally and long time experience.
      The images of the Text-Fabric UI seem to promise even more, but I have not tried it yet.
      During my exercises on SHEBANQ, it semed to be powerful for some purposes, and for some others less.
      This has nothing to do with any rating or grading, but is the normal nature of at least all man made things on this earth.
    </p>
    <p>
        Some ideas have grown, about an entirely different shape, made by none-academics for none-academics, using the same precious data:
        This could be done trough Text-Fabric's Python3 API, but there are a number of factors, that are all together hindering me strongly:
    </p>
    <ul>
      <li>Yes, the MQL-DB seems to be more object-oriented, seems to be working with a direct object-tree, may be providing a grater vision.
          There are some (in IT-terms) ancient data about SQL available, derived form my VB-6 times, and same age MS-Access.
          I'm standing for environmentalism, or let's say 'respect for the creation', do not want tho throw anything away, only for something different has come out.
          I might be stubborn or conservative, when I'm seeing a table-oriented DB as closer related to the Bible, that I'm still seeing as a text.</li>
      <li>I had terminated my age of bracket-less languages about 2001 with VB-6, and first hardly converted to C++, and later softly to C#.
          Yes, brackets are/were having some disadvantages, a simple and lonley '}' is not telling to wich counterpart it belongs to.
          But since IDE's are colorizing them, and even displaying binding-lines, this topic is off the table.
          I really love the block(){in(){block(){in(){block}}}}…-structure', I can not imagine to turn once more to anything else, call me 'stupid' if you want.</li>
      <li>
          My carbon-hydrogen and bi-hydrogen-oxyde based VPPC (very personal proteine computer) is aging, free storage-space and MIPS are getting rarer.
          Therefore I'm not willing or able to learn some next languages, only for a single purpose.
          I want a good part of the capacity and perforance being left for the Bible itself, the one and only motivation for everything mentioned here.<br/>
          <img src="images/Python.png" style="width: 4em; padding-right: 0.5em; float: left">
          Last but not least, I'm not necessarily the best friend of poisonous serpents…
          <br/>…even if I maybe have the might to tramle on them…
          <br/>…laugh me out, if you want to…</li>
    </ul>
</body>
</html>
