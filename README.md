<div align="center">

<img src="art/banner.svg" alt="Next station: Pandari Chundru. A metro train crosses Hyderabad at night, under an orange moon with eyes." width="100%">

### Mind the gap between *what the data says* and *what really happened.*

I'm Pandari, an Associate Consultant at IT Xperts Hub in Hyderabad.<br>
By day I trace HxGN EAM transactions through SQL Server. By night I build things like these.

<img src="art/line.svg" alt="The line: SINK, Windward Isles, Inkwisp, EAM Academy, Portfolio, Web logs, Brain MRI, 262" width="100%">

<sub>Eight stops. Most signs and pictures below are doors. The orange moon is sAI. It follows me everywhere.</sub>

</div>

<br>

<a href="https://sink-ocean.vercel.app/"><img src="art/stop-1.svg" alt="Stop 1: SINK. Mind the water." width="100%"></a>

<table><tr>
<td width="50%"><a href="https://sink-ocean.vercel.app/#reef"><img src="art/reef.webp" alt="An octopus on a coral reef"></a></td>
<td width="50%"><a href="https://sink-ocean.vercel.app/#bay,sunset"><img src="art/dolphins.webp" alt="A dolphin leaping at sunset"></a></td>
</tr></table>

**Write a worry on the water and let it go.** It turns to sea glass and a reef grows around it. A 3D ocean that runs in your browser. [Step in](https://sink-ocean.vercel.app/)

<a href="https://windward-isles.vercel.app/"><img src="art/stop-2.svg" alt="Stop 2: Windward Isles. Mind the edge of the world." width="100%"></a>

<table><tr>
<td width="50%"><a href="https://windward-isles.vercel.app/"><img src="art/carpet.webp" alt="A flying carpet over a turquoise lagoon, facing a stone arch with a waterfall"></a></td>
<td width="50%"><a href="https://windward-isles.vercel.app/"><img src="art/village.webp" alt="A stilt village with thatched roofs and rope bridges over green water"></a></td>
</tr></table>

**The tide has stopped, and only a carpet can bring it home.** Ring the wind bells, ride a volcano's breath, keep a letter dry. Fly too far and the wind turns you round, politely. [Take off](https://windward-isles.vercel.app/)

<a href="https://inkwisp.vercel.app"><img src="art/stop-3.svg" alt="Stop 3: Inkwisp. Mind the crumbs." width="100%"></a>

<table><tr>
<td width="50%"><a href="https://inkwisp.vercel.app"><img src="art/board.webp" alt="Sticky notes joined by arrows on a dotted board"></a></td>
<td width="50%"><a href="https://inkwisp.vercel.app/eraser.html"><img src="art/eraser.webp" alt="Eraser Lab with a 3D eraser and brush"></a></td>
</tr></table>

**A whiteboard that remembers paper.** The eraser wears down and leaves crumbs, and there is a broom to sweep them up. New: it works offline, keeps a backup and a Trash, exports PDFs with searchable text and reads handwriting in four languages. [Draw something](https://inkwisp.vercel.app) or [just rub things out](https://inkwisp.vercel.app/eraser.html)

<a href="https://eam-academy.vercel.app/"><img src="art/stop-4.svg" alt="Stop 4: EAM Academy. Mind the pump." width="100%"></a>

<table><tr>
<td width="50%"><img src="art/academy.webp" alt="EAM Academy sign-in page, with a centrifugal pump beside the team sign-in form"></td>
<td width="50%"><img src="art/academy-home.webp" alt="EAM Academy home: continue from the next record, beside a steel centrifugal pump, PUMP-001"></td>
</tr></table>

**Learn asset management by fixing one pump.** 187 lessons and 110 SQL problems about machines, work orders and the people who forgot to close them. Every lesson is now in plain words, and every query explains itself line by line, running in your browser on SQLite compiled to WebAssembly. Members only, behind a PIN.

<a href="https://pandarichundru.vercel.app"><img src="art/stop-5.svg" alt="Stop 5: Portfolio. Mind the robot." width="100%"></a>

<table><tr>
<td width="50%"><a href="https://pandarichundru.vercel.app"><img src="art/portfolio.webp" alt="Portfolio home with the Hyderabad skyline and sAI"></a></td>
<td width="50%"><a href="https://pandarichundru.vercel.app"><img src="art/keyboard.webp" alt="A 3D keyboard where each key is a tool used in a project"></a></td>
</tr></table>

**A skyline that keeps Hyderabad time,** a keyboard made of projects, and sAI, who will [answer your questions about me](https://pandarichundru.vercel.app/chat).

<a href="https://github.com/pandarichundru/spark-dataframe-rdd-analytics"><img src="art/stop-6.svg" alt="Stop 6: Web logs. Mind the 500s." width="100%"></a>

**765,138 web requests, questioned with Spark.** One very chatty server, one patient notebook. [Read the log](https://github.com/pandarichundru/spark-dataframe-rdd-analytics)

<a href="https://github.com/pandarichundru/Brain-Tumor-"><img src="art/stop-7.svg" alt="Stop 7: Brain MRI. Mind the overfitting." width="100%"></a>

**Three models looked at brain scans, and the simplest one won.** What I learned from the famous one losing. [See the verdict](https://github.com/pandarichundru/Brain-Tumor-)

<a href="https://lunar-262.vercel.app"><img src="art/stop-8.svg" alt="Stop 8: 262. Mind the second hand." width="100%"></a>

<table><tr>
<td width="50%"><a href="https://lunar-262.vercel.app"><img src="art/moon.webp" alt="A steel moon watch rising from behind a pale lunar ridge"></a></td>
<td width="50%"><a href="https://lunar-262.vercel.app/#anatomy"><img src="art/apart.webp" alt="The watch opened into thirteen labelled layers"></a></td>
</tr></table>

**A crystal shakes 262,144 times so one hand can move once.** Scroll and the watch comes apart, layer by layer. Tap a gear and it steps forward to be looked at. Then somebody turns off the Sun. An independent study, not affiliated with Bulova. [Wind it up](https://lunar-262.vercel.app)

<br>

## Ticket inspection

Please have your SQL ready. One of these machines was never repaired. Which query finds it?

<table><tr><td>

| asset |
|---|
| PUMP-001 |
| MOTOR-001 |
| COMP-001 |

</td><td>

| work_order | asset |
|---|---|
| 101 | PUMP-001 |
| 102 | MOTOR-001 |

</td></tr></table>

<details>
<summary><b>A.</b> &nbsp;<code>assets a JOIN work_orders w ON w.asset = a.asset</code></summary>
<br>

**Wrong platform.** You get PUMP-001 and MOTOR-001. The forgotten machine vanished without a word, which is exactly how it got forgotten.

</details>

<details>
<summary><b>B.</b> &nbsp;<code>assets a LEFT JOIN work_orders w ON w.asset = a.asset WHERE w.asset IS NULL</code></summary>
<br>

**Ticket valid.** COMP-001, the air compressor. The left join keeps every asset, and the empty side tells you who was left out. Most of my working day is this query wearing different clothes.

</details>

<details>
<summary><b>C.</b> &nbsp;Ask the night shift</summary>
<br>

**Also correct,** and often faster. But they will want it in a work order.

</details>

<br>

<details>
<summary><b>Lost property</b> &nbsp;(tools, papers, where I have been)</summary>
<br>

| | |
|---|---|
| **Every day** | SQL Server, HxGN EAM, SQL, Python |
| **Often** | Spark, Pandas, JavaScript, AWS |
| **Stamped** | Hexagon Navigation, AWS Cloud Practitioner, Data Engineering with Databricks |
| **Studied** | MSc Computer Science, University of East London. B.Tech, Swarnandhra College |
| **Before this** | Reviewing AI-written Python and SQL at Outlier |

</details>

<br>

<a href="mailto:pandarichundru@gmail.com"><img src="art/ticket.svg" alt="Return ticket: your data to a clear answer. Say hello at pandarichundru@gmail.com" width="100%"></a>

<div align="center">

**[Website](https://pandarichundru.vercel.app)** · **[LinkedIn](https://www.linkedin.com/in/pandari-sainath-chundru-200bb2205/)** · **[Email](mailto:pandarichundru@gmail.com)**

*This train terminates here. Please take your ideas with you.*

</div>
