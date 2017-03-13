<html>
<head>
	<meta http-equiv="content-type" content="text/html; charset=windows-1252"/>
	<title></title>
	<style type="text/css">
		p.sdendnote { margin-left: 0.6cm; text-indent: -0.6cm; margin-bottom: 0cm; font-size: 10pt; line-height: 100% }
		h1 { margin-bottom: 0.21cm }
		h1.cjk { font-family: "Microsoft YaHei"; font-size: 18pt }
		h1.ctl { font-family: "Arial"; font-size: 18pt }
		h2.western { font-family: "Liberation Sans", sans-serif; font-size: 16pt }
		h2.cjk { font-family: "Microsoft YaHei"; font-size: 16pt }
		h2.ctl { font-family: "Arial"; font-size: 16pt }
		a:link { so-language: zxx }
		a.sdendnoteanc { font-size: 57% }
	</style>
</head>
<body lang="en-US" dir="ltr">
<p>Names : Anthony Jahn ; Louis Aud&eacute;on</p>
<h1>1. TOPIC/ TITLE</h1>
<p>Listening to plants</p>
<p>SDG addressed: (15) life on land</p>
<p>Topics addressed : Internal plant vibratory mechanisms.</p>
<p>Motivations : Curiosity about biology, electricity and mechanics.</p>
<h1>2. Project Description</h1>
<p>Although plants transmit vibrations, the original question posed
was to investigate whether plants create sporadic or periodic
vibrations that can be considered as &ldquo;sound&rdquo; or at least
converted into an audible sensation. Our attention turned to the
examination of plant bioelectricity, inspired by the &ldquo;Pulsu(m)
Plantae&rdquo; project<a class="sdendnoteanc" name="sdendnote1anc" href="#sdendnote1sym"><sup>i</sup></a>.
As do mammals, plants generate measurable bioelectrical signals using
ions as charge carriers. Thus, picking up bioelectric signals
involves interacting with these ionic charge carriers and transducing
ionic currents into electric currents required by wires and
electronic instrumentation (Neuman, 2000)<a class="sdendnoteanc" name="sdendnote2anc" href="#sdendnote2sym"><sup>ii</sup></a>.</p>
<p>Our intentions are both scientific and reflective; capturing plant
reactions modifies our relation to them and more generally the world
surrounding us. It can be a new kind of interaction with plants,
because we can touch, see, smell and, sometimes, eat plants, but we
don&rsquo;t listen or interact with plants as they respond to
exterior stimuli (movement, light, sound).</p>
<p>In addition, we consider that our project contributes to the
United Nation&rsquo;s Sustainable Development Goals (and in
particular the SDG 15)<a class="sdendnoteanc" name="sdendnote3anc" href="#sdendnote3sym"><sup>iii</sup></a>.
Although the stated objectives focus specifically on managing forests
sustainably, the SDG&rsquo;s goal is to promote biodiversity and
protection of all ecosystems. Further, development, climate and
environment are inextricably linked (Ansuategi et al, 2015)<a class="sdendnoteanc" name="sdendnote4anc" href="#sdendnote4sym"><sup>iv</sup></a>.
The SDGs cannot be met without a dynamic approach to climate change,
but resolving the problems posed by climate change means attaining
the SDGs. Increasing public awareness through novel interactions with
plants can increase public attention to wider ecological issues.</p>
<p>Learning objectives include some aspects of biology touching plant
cellular structure, measurement physics, and applied electronics.</p>
<p>We need to capture input through a sensor in order to transform
the data into visible and audible renditions. Our first technical
questions turned around the kind of sensor capable of measuring what
might be infinitesimally small vibrations. We examined:</p>
<ul>
	<li/>
<p>Accelerometers, which measure changes in velocity and
	therefore vibration. They typically use piezo crystals that create a
	change in electrical tension when placed under stress. They are also
	typically mounted on an electrical board which precludes placing
	them on a plant leaf or root.
	(<a href="https://learn.sparkfun.com/tutorials/accelerometer-basics">https://learn.sparkfun.com/tutorials/accelerometer-basics</a>)</p>
	<li/>
<p>A simpler piezoelectric sensor using the same principles as
	above, but taking the form of a round disk that could be more easily
	attached to the plant.
	(<a href="http://www.interface-z.fr/pronfiture/contact/152-vibrations-piezoelectrique.html">http://www.interface-z.fr/pronfiture/contact/152-vibrations-piezoelectrique.html</a>)</p>
	<li/>
<p>The price of captors rise exponentially in relation to
	their precision. Affordable captors seemed incapable of the
	precision necessary. We then turned our attention to commonly
	available bioelectric sensors. Bioelectric sensors use biopotential
	electrodes to convert biological ionic charges into electronic
	charges. These include electrocardiogram (heart), Electromyogram
	(muscle), Electroencephalogram (brain) and Galvanic skin reflex
	(skin).</p>
</ul>
<p>We chose to start with an affordable ECG sensor.</p>
<p>Experimental dispositif :</p>
<p>Three ECG sensors are attached in various points on an aloe-vera
plant. These sensors are in turn connected to an AD8232 integrated
circuit card, that communicates the ECG values to an Arduino Uno
card. A second circuit based on an LM386 chip acts as an audio
amplifier. Coding is in Arduino and Processing for the visual
representation.</p>
<p>Ideally, the final result would take form as an outdoor park
installation allowing passers-by to interact directly.</p>
<h1>3. Specific Learning Goals and Essential
Questions</h1>
<p>We expect to acquire a better understanding of bioelectrical
signals and how to capture them. Also, how to transform and visualize
the resulting data. We will consider that the project as a success if
our prototype can capture plant bioelectrical signals and transform
them into sounds.</p>
<p>We have, both of us, basic knowledge about electronics. It will be
useful to achieve the project regarding to what we need (sensors&hellip;).</p>
<h1>4. Project Plan</h1>
<p>Research, brainstorming :</p>
<ul>
	<li/>
<p>Research on related projects (see Zotero catalog here :
	<a href="https://www.zotero.org/groups/listen_plants/items">https://www.zotero.org/groups/listen_plants/items</a>)</p>
	<li/>
<p>Journal :
	<a href="https://github.com/Anthony-CRIM2/Listening-to-Plants/wiki/Journal">https://github.com/Anthony-CRIM2/Listening-to-Plants/wiki/Journal</a></p>
</ul>
<p>Method :  ECG sensor</p>
<h2>Tasks</h2>
<ul>
	<li/>
<p>Gather materials and begin tests (6h)</p>
	<li/>
<p>First electronic circuit proposal (2h)</p>
	<li/>
<p>First arduino programme proposal (4h)</p>
	<li/>
<p>Get sensor datas (1h)</p>
	<li/>
<p>Transform sensor data into sound frequencies (2h)</p>
</ul>
<p>Produce final prototype (4)</p>
<ul>
	<li/>
<p>Approve electronic circuit (1h)</p>
	<li/>
<p>Approve arduino programme (1h)</p>
	<li/>
<p>Welding (1h)</p>
	<li/>
<p>Arduino wood box (1h)</p>
</ul>
<p>(Optional) Outdoor dispositive, to be determined</p>
<h1>5. Resources</h1>
<h2>Tools</h2>
<p>Laser cut</p>
<p>Solder</p>
<p>Breadboard</p>
<p>Computer with arduino software</p>
<h2>Materials &amp; cost</h2>
<ul>
	<li/>
<p>Arduino [<a href="https://store.arduino.cc/product/GBX00066">https://store.arduino.cc/product/GBX00066</a>]
	&lt; 30$</p>
	<li/>
<p>Buzzer / speaker [<a href="https://www.sparkfun.com/products/11089">https://www.sparkfun.com/products/11089</a>]
	&lt; 5$</p>
	<li/>
<p>SparkFun Single Lead Heart Rate Monitor - AD8232
	[<a href="https://www.sparkfun.com/products/12650">https://www.sparkfun.com/products/12650</a>]
	&lt; 20$</p>
	<li/>
<p>Cables
	[<a href="http://snootlab.com/lang-en/wires/20-kit-10-hq-wires-6-m-m.html">http://snootlab.com/lang-en/wires/20-kit-10-hq-wires-6-m-m.html</a>]
	&lt; 5$</p>
	<li/>
<p>Resistors
	[<a href="http://snootlab.com/lang-en/parts/193-resistors-1-mohms-5-1-4w.html">http://snootlab.com/lang-en/parts/193-resistors-1-mohms-5-1-4w.html</a>]
	&lt; 5$ (1$x2 or1$ x3)</p>
</ul>
<p>Maximum estimated cost: 65$</p>
<h1>6. Potential Risks &amp; Challenges</h1>
<p>This is an experiment and we could easily be looking for answers
both in the wrong place (errors concerning the choice of sensor) and
on an impossible subject (maybe plants don&rsquo;t make sound after
all).</p>
<p>What about using this project outdoors? Unknowns remain about
place, dispositive for user interaction, vandalism.</p>
<h1>7. References</h1>
<div id="sdendnote1">
	<p class="sdendnote"><a class="sdendnotesym" name="sdendnote1sym" href="#sdendnote1anc">i</a>&ldquo;Pulsu(m)
	Plantae.&rdquo; Accessed November 12, 2016.
	http://lessnullvoid.cc/pulsum/.<br/>
<br/>

	</p>
</div>
<div id="sdendnote2">
	<p class="sdendnote"><a class="sdendnotesym" name="sdendnote2sym" href="#sdendnote2anc">ii</a>Neuman,
	M. R. &ldquo;Biopotential Electrodes.&rdquo; In The Biomedical
	Engineering Handbook: Second Edition, CRC Press LLC. Boca Raton:
	Joseph D. Bronzino, 2000.
	http://www.fis.uc.pt/data/20062007/apontamentos/apnt_134_5.pdf.<br/>
<br/>

	</p>
</div>
<div id="sdendnote3">
	<p class="sdendnote"><a class="sdendnotesym" name="sdendnote3sym" href="#sdendnote3anc">iii</a>&ldquo;Goal
	15 .:. Sustainable Development Knowledge Platform.&rdquo; Accessed
	March 13, 2017. https://sustainabledevelopment.un.org/sdg15.<br/>
<br/>

	</p>
</div>
<div id="sdendnote4">
	<p class="sdendnote"><a class="sdendnotesym" name="sdendnote4sym" href="#sdendnote4anc">iv</a>Ansuategi,
	A, Gre&ntilde;o, P, Houlden, V, and et. al. &ldquo;The Impact of
	Climate Change on the Achievement of the Post-2015 Sustainable
	Development Goals.&rdquo; HR Wallingford-Metroeconomica-CDKN, May
	2015.
	https://cdkn.org/wp-content/uploads/2015/05/Impact-of-climate-on-SDGs-technical-report-CDKN.pdf.<br/>
<br/>

	</p>
</div>
</body>
</html>