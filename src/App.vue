<script setup>
import { computed, nextTick, ref } from "vue";

const profile = {
  name: "Joseph Nunag-Tiotangco",
  // role: "Software Engineer",
  //JT-2026/12/19 - drop the role label above the hero name
  // summary:
  //   "Software Engineer experienced in business application development, system enhancement, API and database-backed workflows, production support, and full-stack project implementation. My background in audit and business analysis gives me a stronger ability to understand business rules, trace issues, and build practical software solutions.",
  //JT-2026/11/23 - write the profile summary in first person
  // summary:
  //   "I’m a software engineer with experience in business application development, system enhancement, API and database-backed workflows, production support, and full-stack projects. My background in audit and business analysis helps me understand business rules, trace issues, and build practical solutions.",
  //JT-2026/12/02 - summarize the audit background and engineering work
  // summary:
  //   "My audit background helps me turn business rules into working features and trace production issues.",
  //JT-2026/12/19 - tell the audit-to-engineering story in the hero intro
  summary:
    "I audited IT systems at Puregold and Eastern Telecoms from 2013 to 2019, then switched sides and started building them. I'm now a software engineer at iRipple, working on point-of-sale software, ERP integrations and APIs. I also make games.",
  links: [
    {
      label: "GitHub",
      href: "https://github.com/josephntiotangco"
    },
    // {
    //   label: "ATOP Demo",
    //   href: "https://auditortimeoutputprogress.vercel.app/"
    // },
    // {
    //   label: "KFPT Demo",
    //   href: "https://kfpt-web.vercel.app/"
    // },
    //JT-2026/12/02 - add the pinoy struggle game to the hero links
    // {
    //   label: "Play Pinoy Struggle",
    //   href: "https://pinoy-struggle.jnt-side.quest"
    // }
    //JT-2026/12/19 - keep the hero links to github and the career-switch article; the demos are listed under projects
    {
      label: "Career-switch article",
      href: "https://dev.to/josephntiotangco/from-internal-auditor-to-software-engineer-21gf"
    }
  ]
};

//JT-2026/12/19 - split the name so the hero can show it on two lines
const nameBreak = profile.name.indexOf(" ");
const firstName = profile.name.slice(0, nameBreak);
const lastName = profile.name.slice(nameBreak + 1);

//JT-2026/12/19 - add the game shown under the hero intro; the embed and the new-tab link use different urls
const heroGame = {
  name: "Pinoy Struggle",
  embed: "https://pinoy-struggle.vercel.app/",
  href: "https://pinoy-struggle.jnt-side.quest",
  //JT-2027/01/01 - point to the survival rpg release from the hero caption
  release: "https://t0cino.itch.io/pinoy-struggle"
};

//JT-2026/12/19 - drop the capability cards; the work and projects sections already show this
/*
const capabilities = [
  {
    title: "Application Engineering",
    // details:
    //   "C#, .NET, Ruby on Rails, PHP, Avalonia UI, WPF, Xamarin Forms, issue analysis, debugging, maintenance, and production support."
    //JT-2026/10/03 - describe application engineering outcomes clearly
    // details:
    //   "Develops, enhances, and supports business applications using C# and .NET, including issue investigation, debugging, maintenance, and production support."
    //JT-2026/11/23 - write capability descriptions in first person
    // details:
    //   "I develop, enhance, and support business applications in C# and .NET, including issue investigation, debugging, maintenance, and production support."
    //JT-2026/12/02 - shorten the application engineering summary
    details: "I build and maintain C# and .NET applications and resolve production issues."
  },
  {
    title: "Business Systems",
    // details:
    //   "Requirements analysis, functional specifications, workflow review, user acceptance testing, go-live support, and client issue handling."
    //JT-2026/10/03 - describe business systems work in employer-facing terms
    // details:
    //   "Turns business requirements into practical software features through process analysis, clear documentation, testing, go-live preparation, and client support."
    //JT-2026/11/23 - write capability descriptions in first person
    // details:
    //   "I turn business requirements into working features through process analysis, documentation, testing, go-live preparation, and client support."
    //JT-2026/12/02 - summarize the business systems workflow
    details: "I document requirements, validate features with users, and support client rollouts."
  },
  {
    title: "Full-Stack Development",
    // details:
    //   "Vue, Vite, Pinia, Axios, ASP.NET Core Web API, authentication flows, dashboards, reports, and database-backed applications."
    //JT-2026/10/03 - describe full stack work in hr-friendly language
    // details:
    //   "Delivers complete web applications with user-facing pages, backend services, databases, secure user accounts, dashboards, reports, and e-commerce workflows using modern .NET and Blazor."
    //JT-2026/11/23 - write capability descriptions in first person
    // details:
    //   "I build complete web applications: user-facing pages, backend services, databases, secure accounts, dashboards, reports, and e-commerce workflows with .NET and Blazor."
    //JT-2026/12/02 - focus the web summary on product features
    details: "I build web apps from interface to database, including dashboards and checkout flows."
  },
  {
    // title: "Mobile and Utilities",
    //JT-2026/10/03 - include mobile and ai delivery capabilities
    // title: "Mobile Development and AI-Assisted Delivery",
    //JT-2026/12/02 - shorten the mobile and ai card title
    title: "Mobile Development & AI",
    // details:
    //   ".NET MAUI, Kotlin Android, Jetpack Compose, Room, WorkManager, QR scanning, SMS scheduling, and local data workflows."
    // details:
    //   "Builds cross-platform mobile applications using .NET MAUI, C#, and XAML, while using AI-assisted tools for research, analysis, prototyping, documentation, and productivity improvements with human review."
    //JT-2026/11/23 - write capability descriptions in first person
    // details:
    //   "I build cross-platform mobile apps with .NET MAUI, C#, and XAML. I also use AI tools for research, prototyping, and documentation, always with human review."
    //JT-2026/12/02 - summarize mobile work and reviewed ai use
    details: "I build cross-platform apps with .NET MAUI and review AI-assisted prototypes and drafts."
  }
];
*/

//JT-2026/10/03 - group verified technical skills for quick portfolio scanning
/*
const technicalSkills = [
  {
    category: "Application & Web",
    // skills: ["C#", ".NET", "ASP.NET Core", "Blazor", "Vue 3", "Vite", "PHP", "Ruby on Rails"]
    //JT-2026/11/19 - include browser game development technologies
    skills: ["C#", ".NET", "ASP.NET Core", "Blazor", "Vue 3", "Vite", "JavaScript", "HTML5", "CSS3", "PHP", "Ruby on Rails"]
  },
  {
    category: "Data, APIs & Security",
    skills: ["REST APIs", "Entity Framework Core", "MySQL", "SQL Server", "JWT", "Authentication", "API Integration"]
  },
  {
    category: "Mobile Development",
    skills: [".NET MAUI", "XAML", "Kotlin", "Jetpack Compose", "Xamarin Forms", "Room", "WorkManager"]
  },
  {
    category: "Desktop & Device Features",
    // skills: ["WPF", "Avalonia UI", "QR Scanning", "ZXing.Net.Maui", "Camera APIs", "SmsManager"]
    //JT-2026/11/16 - include game client technologies from the godot project
    skills: [
      "WPF",
      "Avalonia UI",
      "Godot 4.7",
      "rAthena",
      "Game Networking",
      "Shaders",
      "Pathfinding",
      "QR Scanning",
      "ZXing.Net.Maui",
      "Camera APIs",
      "SmsManager"
    ]
  },
  {
    category: "Engineering Delivery",
    skills: ["Git", "GitHub", "Debugging", "Production Support", "UAT", "Database Workflows", "E-commerce Workflows"]
  },
  {
    category: "AI-Assisted Delivery",
    skills: ["Prompt Engineering", "AI Agents", "AI-Assisted Research", "Prototyping", "Documentation", "Human Review"]
  }
];
*/

//JT-2026/12/19 - regroup the skills into plain categories for the tools list and drop the generic entries
const technicalSkills = [
  {
    category: "Web and backend",
    skills: [
      "C#",
      ".NET",
      "ASP.NET Core",
      "Blazor",
      "Entity Framework Core",
      "Vue 3",
      "Pinia",
      "Vite",
      "JavaScript",
      "HTML",
      "CSS",
      "PHP",
      "Ruby on Rails"
    ]
  },
  {
    category: "Data and APIs",
    skills: ["REST APIs", "SQL Server", "MySQL", "JWT authentication"]
  },
  {
    category: "Mobile",
    skills: [".NET MAUI", "XAML", "Xamarin Forms", "Kotlin", "Jetpack Compose", "Room", "WorkManager"]
  },
  {
    category: "Desktop",
    skills: ["WPF", "Avalonia UI"]
  },
  {
    category: "Games",
    skills: ["Godot 4.7", "rAthena", "shaders", "pathfinding", "game networking"]
  },
  {
    category: "Workflow",
    skills: ["Git", "GitHub", "UAT and go-live support", "production support", "AI coding assistants"]
  }
];

const workExperience = [
  {
    // company: "Iripple Inc.",
    //JT-2026/12/19 - use the same company spelling as the trainings
    company: "iRipple Inc.",
    period: "March 2019 - Present",
    //JT-2026/12/19 - add a short period for the left column; the full period stays as its title text
    shortPeriod: "2019 – now",
    // roles: [
    //   "Business Analyst",
    //   "Senior Business Analyst",
    //   "Senior Software Developer",
    //   "Software Engineer"
    // ],
    //JT-2026/12/19 - write the roles as one line so the progression reads naturally
    rolesText: "Business Analyst, Senior Business Analyst, Senior Software Developer, now Software Engineer",
    // summary:
    //   "Current Software Engineer role after progressing from business analysis into software development. Work includes POS systems, ERP integration, API support, client enhancements, production issue fixing, deployment support, user acceptance testing, and business-rule implementation."
    //JT-2026/12/02 - highlight retail engineering responsibilities
    summary: "Develop and support POS software, ERP integrations, and APIs. Deliver client enhancements and support testing and deployments."
  },
  {
    company: "Eastern Telecommunications Philippines Inc.",
    period: "March 2018 - March 2019",
    //JT-2026/12/19 - add a short period for the left column; the full period stays as its title text
    shortPeriod: "2018 – 2019",
    // roles: ["Auditor III"],
    //JT-2026/12/19 - write the roles as one line so every job uses the same field
    rolesText: "Auditor III",
    // summary:
    //   "Handled operations audit, process review, audit planning, SAP MM utilization review, customer activation review, billing systems, and inventory systems post-implementation review."
    //JT-2026/12/02 - summarize operations and systems audit work
    summary: "Audited operations and reviewed SAP MM, customer activation, billing, and inventory systems."
  },
  {
    company: "Puregold Price Club Inc.",
    period: "August 2013 - March 2018",
    //JT-2026/12/19 - add a short period for the left column; the full period stays as its title text
    shortPeriod: "2013 – 2018",
    // roles: ["Audit Assistant", "Junior Auditor", "Internal Audit roles"],
    //JT-2026/12/19 - write the promotion as a sequence instead of a flat list of roles
    rolesText: "Audit Assistant, then Junior Auditor and other internal audit roles",
    // summary:
    //   "Built foundation in information systems audit, data integrity review, access control review, SDLC quality assurance, process automation, audit supervision, and documentation."
    //JT-2026/12/02 - summarize systems audit and quality assurance work
    summary: "Reviewed IT controls and data integrity, tested system changes, and automated audit workflows."
  }
];

//JT-2026/12/19 - reorder the projects: pinoy struggle first, then the ones with live demos or public source
const projects = [
  //JT-2026/11/19 - add pinoy struggle browser game project with preview
  {
    name: "Pinoy Struggle",
    //JT-2026/11/23 - mark pinoy struggle as the featured project
    // featured: true,
    //JT-2026/12/19 - drop the featured card; the game is embedded in the hero instead
    // type: "Browser arcade fighting game",
    //JT-2026/12/19 - say what it is plainly, in lowercase so it reads after the project name
    type: "browser arcade game",
    stack: ["JavaScript", "HTML5", "CSS3", "Responsive Touch Controls"],
    // summary:
    //   "Single-player arcade fighter set in Tondo, Manila, where players control Juan through nine challengers using keyboard or mobile touch controls.",
    //JT-2026/11/23 - set the game description in the philippines instead of tondo, manila
    // summary:
    //   "Single-player arcade fighter set in the Philippines, where players control Juan through nine challengers using keyboard or mobile touch controls.",
    //JT-2026/12/02 - describe the expanded roster and three game modes
    // summary:
    //   "Browser arcade game set in the Philippines with five playable fighters. Face 25 Arena opponents, clear 36 Survival waves across 12 arenas, or play the nine-chapter Street Run solo or in local two-player co-op. Includes online leaderboards.",
    //JT-2026/12/19 - lead with the genre and list the three modes in one sentence
    summary:
      "Arcade fighting game set in the Philippines, played in the browser. Five fighters, three modes (25-opponent Arena, 36-wave Survival, and a nine-chapter Street Run with local two-player co-op) and online leaderboards.",
    link: "https://pinoy-struggle.vercel.app/",
    // linkLabel: "Play game",
    //JT-2026/12/19 - shorten the proof label
    linkLabel: "Play",
    repository: "https://github.com/josephntiotangco/pinoy-struggle"
    // embed: "https://pinoy-struggle.vercel.app/"
    //JT-2026/12/19 - the hero game holds the embed now; project rows no longer embed the game
  },
  //JT-2026/12/26 - add the pinoy struggle survival rpg and link its public project page
  {
    name: "Pinoy Struggle: Survival RPG",
    // type: "game in development",
    //JT-2027/01/01 - the game is officially released on itch.io
    type: "free game for browser and Windows",
    stack: ["Godot 4.8", "GDScript", "Blender"],
    // summary:
    //   "Chibi survival RPG about everyday life in the Philippines, for one or two players on one screen. Nine story chapters, in English and Filipino. Demo planned for March 2027.",
    //JT-2027/01/01 - match the released version on itch.io
    summary:
      "Chibi survival RPG about everyday life in the Philippines, for one or two players on one screen. Ten story chapters, in English and Filipino. Out now on itch.io.",
    //JT-2027/01/01 - add the official itch.io release and its widget
    release: "https://t0cino.itch.io/pinoy-struggle",
    releaseWidget: "https://itch.io/embed/5778323?linkback=true",
    link: "https://github.com/josephntiotangco/pinoy-struggle-multi-platform-showcase",
    linkLabel: "Project page"
  },
  {
    name: "ATOP - Auditor Time Output Progress",
    // type: "Full-stack audit workflow",
    //JT-2026/12/19 - lowercase the type so it reads after the project name
    type: "full-stack audit workflow",
    stack: ["ASP.NET Core Web API", "Vue 3", "Entity Framework Core", "MySQL", "JWT"],
    // summary:
    //   "Audit workflow system for workspace registration, task management, auditor daily updates, dashboard monitoring, report submission, and reviewer workflow.",
    //JT-2026/12/02 - highlight the core audit workflow
    summary: "Assign audit tasks, track daily progress, and submit reports for review.",
    link: "https://auditortimeoutputprogress.vercel.app/"
  },
  {
    // name: "EcomAPI_kfpt and VueKFPTWeb_Mod",
    //JT-2026/08/13 - simplify deployed project display name
    name: "KFPT Web",
    // type: "E-commerce web system",
    //JT-2026/12/19 - lowercase the type so it reads after the project name
    type: "e-commerce web system",
    stack: ["ASP.NET Core", "Vue", "Pinia", "Axios", "SQL Server"],
    // summary:
    //   "Backend API and frontend web application covering products, categories, cart, orders, authentication, password reset, email confirmation, and order management.",
    //JT-2026/12/02 - summarize the storefront and order workflow
    summary: "Online storefront with a product catalog, cart, customer accounts, and order management.",
    link: "https://kfpt-web.vercel.app/",
    //JT-2026/12/19 - add the dated public post that shows when it was first shared
    post: "/assets/fb-jul-2025.jpg"
  },
  //JT-2026/11/16 - add godot classic ro client project
  {
    name: "Classic RO Godot Client",
    // type: "Game development prototype",
    //JT-2026/12/19 - lowercase the type so it reads after the project name
    type: "game development prototype",
    stack: ["Godot 4.7", "C#", ".NET 8", "rAthena", "Shaders"],
    // summary:
    //   "Experimental classic MMORPG client built with Godot and C#, featuring local rAthena connectivity, character selection, map loading, NPC interaction, chat, and HUD workflows.",
    //JT-2026/12/02 - summarize the playable prototype features
    summary: "Experimental MMORPG client with character selection, map loading, NPC interactions, and chat on a local rAthena server.",
    // link: "https://github.com/josephntiotangco/godot-classicro",
    // linkLabel: "View source on GitHub"
    //JT-2026/12/19 - the link is the source repository, so list it as the repository proof
    repository: "https://github.com/josephntiotangco/godot-classicro"
  },
  {
    name: "FriendLy Ice Breaker",
    // type: "Cross-platform mobile app",
    //JT-2026/12/19 - lowercase the type so it reads after the project name
    type: "cross-platform mobile app",
    stack: [".NET MAUI", "C#", "XAML", "Local JSON"],
    // summary:
    //   "Bilingual mobile app with English and Filipino randomized conversation prompts, local question banks, language selection, and mobile-first UI flow."
    //JT-2026/12/02 - highlight bilingual conversation prompts
    summary: "Mobile app with randomized conversation starters in English and Filipino.",
    //JT-2026/12/19 - add the dated public post that shows when it was first shared
    post: "/assets/fb-apr-2026.jpg"
  },
  {
    name: "SMS Scheduler",
    type: "Android utility",
    stack: ["Kotlin", "Jetpack Compose", "Room", "WorkManager", "SmsManager"],
    // summary:
    //   "Android application for composing, sending, and scheduling SMS messages with recipient groups, contacts integration, selected weekday schedules, and reboot handling."
    //JT-2026/12/02 - highlight recurring group messages
    summary: "Android utility for scheduling recurring text messages to contacts and groups."
  },
  {
    name: "QRCodeScanner",
    // type: "Mobile scanner",
    //JT-2026/12/19 - lowercase the type so it reads after the project name
    type: "mobile scanner",
    stack: [".NET MAUI", "ZXing.Net.Maui", "Camera API"],
    // summary:
    //   "QR scanning utility that detects QR values through the camera, displays scanned results, opens valid links, and supports reset behavior."
    //JT-2026/12/02 - summarize scanning and opening links
    summary: "Scans QR codes and opens valid links from the results.",
    //JT-2026/12/19 - add the dated public post that shows when it was first shared
    post: "/assets/fb-aug-2025.jpg"
  }
];

//JT-2026/12/19 - sort the trainings newest first for the table
const trainings = [
  //JT-2026/10/03 - add net maui mobile development course credential
  {
    title: "Build Mobile Apps with .NET MAUI, C#, and XAML",
    // meta: "Udemy - October 2026 - 8.5 hours",
    // focus:
    //   "Cross-platform mobile application development using .NET MAUI, C#, and XAML."
    //JT-2026/12/02 - avoid repeating the tools named in the course title
    // focus: "Cross-platform mobile app development."
    //JT-2026/12/19 - show date, provider, and hours as table columns instead of the meta line, and drop focus
    date: "Oct 2026",
    provider: "Udemy",
    hours: 8.5
  },
  //JT-2026/10/01 - add blazor net 9 course credential
  {
    title: "Blazor - The Complete Guide [.NET 9] [2025] [E-commerce]",
    // meta: "Udemy - October 2026 - 11 hours",
    // focus:
    //   "Blazor and .NET 9 application development with e-commerce implementation concepts."
    //JT-2026/12/02 - summarize the practical course focus
    // focus: "Building an online storefront."
    //JT-2026/12/19 - show date, provider, and hours as table columns instead of the meta line, and drop focus
    date: "Oct 2026",
    provider: "Udemy",
    hours: 11
  },
  //JT-2026/09/30 - add ai champion recognition credential
  {
    // title: "AI Champion",
    //JT-2026/12/19 - name the credential type in the course column
    title: "AI Champion, certificate of recognition",
    // meta: "iRipple Inc. - Certificate of Recognition",
    //JT-2026/10/01 - add recognition month for credential ordering
    // meta: "iRipple Inc. - Certificate of Recognition - September 2026",
    // focus:
    //   "Recognized for AI fluency, innovative use of artificial intelligence, and applying AI to improve productivity and create meaningful organizational impact."
    //JT-2026/12/02 - summarize the workplace ai recognition
    // focus: "Recognized for applying AI to improve workplace productivity."
    //JT-2026/12/19 - show date and provider as table columns instead of the meta line, and drop focus
    date: "Sep 2026",
    provider: "iRipple Inc."
  },
  {
    title: "Foundational C# with Microsoft",
    // meta: "freeCodeCamp / Microsoft - 2025",
    // focus: "C# fundamentals and .NET development foundation"
    //JT-2026/12/19 - show date and provider as table columns instead of the meta line, and drop focus; write the two providers with "and"
    date: "2025",
    provider: "freeCodeCamp and Microsoft"
  },
  {
    title: "Vue 3 and .NET Full-Stack Real World App",
    // meta: "Udemy - 2025",
    // focus: "Vue frontend, .NET backend, and full-stack application workflow"
    //JT-2026/12/19 - show date and provider as table columns instead of the meta line, and drop focus
    date: "2025",
    provider: "Udemy"
  },
  {
    title: "MS Tech Sessions - Xamarin Hands-On Session",
    // meta: "Mobile .NET Developers Philippines - 2020",
    // focus: "Mobile development exposure within the .NET ecosystem"
    //JT-2026/12/19 - show date and provider as table columns instead of the meta line, and drop focus
    date: "2020",
    provider: "Mobile .NET Developers Philippines"
  },
  {
    title: "Business Analysis",
    // meta: "Mapua University - 2018",
    // focus: "Requirements analysis, documentation, and process understanding"
    //JT-2026/12/19 - show date and provider as table columns instead of the meta line, and drop focus
    date: "2018",
    provider: "Mapua University"
  },
  {
    title: "IT Project Management",
    // meta: "BusinessCoach Inc. - 2018",
    // focus: "Project coordination, planning, and implementation support"
    //JT-2026/12/19 - show date and provider as table columns instead of the meta line, and drop focus
    date: "2018",
    provider: "BusinessCoach Inc."
  },
  {
    title: "Innovative Thinking System Workshop",
    // meta: "ACG Human Capital Solutions Corporation - 2018",
    // focus: "Structured problem solving, creative thinking, and process improvement"
    //JT-2026/12/19 - show date and provider as table columns instead of the meta line, and drop focus
    date: "2018",
    provider: "ACG Human Capital Solutions Corporation"
  },
  {
    title: "Networking with Windows Active Server",
    // meta: "CNCTC - 2015",
    // focus: "Networking and server administration foundation"
    //JT-2026/12/19 - show date and provider as table columns instead of the meta line, and drop focus
    date: "2015",
    provider: "CNCTC"
  },
  {
    title: "PC Troubleshooting and Networking",
    // meta: "Microcadd - 2015",
    // focus: "Computer hardware, troubleshooting, and networking fundamentals"
    //JT-2026/12/19 - show date and provider as table columns instead of the meta line, and drop focus
    date: "2015",
    provider: "Microcadd"
  }
];

const education = [
  {
    degree: "Master in Information Technology - 30 academic units completed",
    school: "Pamantasan ng Lungsod ng Maynila",
    // focus:
    //   "Graduate-level IT coursework that strengthened my foundation in systems analysis, software development concepts, database-oriented thinking, IT project work, research discipline, and the broader role of information systems in organizations."
    //JT-2026/12/02 - summarize graduate coursework
    focus: "Systems analysis, software development, databases, IT projects, and research."
  },
  {
    degree: "Bachelor of Science in Commerce, Major in Internal Auditing",
    school: "Far Eastern University",
    // focus:
    //   "Developed the analytical, documentation, control review, risk assessment, and evidence-based thinking that later supported my work in information systems audit, business analysis, and software engineering."
    //JT-2026/12/02 - summarize the audit degree focus
    focus: "Risk assessment, internal controls, and audit documentation."
  }
];

//JT-2026/12/19 - add a date to each post and sort the posts oldest first
const evidenceItems = [
  {
    image: "/assets/fb-nov-2021.jpg",
    date: "Nov 2021",
    // caption: "Early desktop application post"
    //JT-2026/12/19 - drop the word post; the section already lists posts
    caption: "Early desktop application"
  },
  {
    image: "/assets/fb-jul-2025.jpg",
    date: "Jul 2025",
    // caption: "KFPT web application public post"
    //JT-2026/12/19 - name the launch the post shows
    caption: "KFPT Web launch"
  },
  {
    image: "/assets/fb-aug-2025.jpg",
    date: "Aug 2025",
    // caption: "QR and free website project post"
    //JT-2026/12/19 - name the scanner app and drop the word post
    caption: "QR scanner and a free website project"
  },
  {
    image: "/assets/fb-oct-2025.jpg",
    date: "Oct 2025",
    caption: "Desktop application memory post"
  },
  {
    image: "/assets/fb-apr-2026.jpg",
    date: "Apr 2026",
    // caption: "FriendLy Ice Breaker mobile app post"
    //JT-2026/12/19 - drop the word post; the section already lists posts
    caption: "FriendLy Ice Breaker mobile app"
  }
];

//JT-2026/08/11 - add public writing evidence to support the career transition timeline
const writingItems = [
  {
    title: "From Internal Auditor to Software Engineer",
    // platform: "DEV Community - August 2020",
    //JT-2026/12/19 - join the platform and month with a comma
    platform: "DEV Community, August 2020",
    // summary:
    //   "A public career-transition article written during the pandemic period, documenting my move from audit and process work into software development.",
    //JT-2026/12/02 - shorten the article description
    summary: "How I moved from internal audit into software development.",
    link: "https://dev.to/josephntiotangco/from-internal-auditor-to-software-engineer-21gf"
  }
];

const selectedEvidence = ref(0);

const currentEvidence = computed(() => evidenceItems[selectedEvidence.value]);

function moveEvidence(direction) {
  selectedEvidence.value =
    (selectedEvidence.value + direction + evidenceItems.length) % evidenceItems.length;
}

//JT-2026/12/19 - let a project open its dated public post in the posts gallery
const postsSection = ref(null);
const postsHeading = ref(null);

function postLabel(image) {
  const item = evidenceItems.find((entry) => entry.image === image);
  return item ? `Public post, ${item.date}` : "Public post";
}

async function showPost(image) {
  const index = evidenceItems.findIndex((entry) => entry.image === image);
  if (index === -1) return;
  selectedEvidence.value = index;
  await nextTick();
  postsSection.value?.scrollIntoView();
  postsHeading.value?.focus({ preventScroll: true });
}
</script>

<template>
  <!-- JT-2026/12/19 - rebuild the page as audit ledger rows; previous layout is in commit d4b241c -->
  <header class="topbar">
    <a class="brand" href="#top">
      <img class="brandMark" src="/assets/jt-logo-192.png" alt="" width="40" height="40" />
      <span>{{ profile.name }}</span>
    </a>
    <nav class="nav" aria-label="Primary">
      <a href="#experience">Work</a>
      <a href="#projects">Projects</a>
      <a href="#posts">Posts</a>
      <a href="#training">Training</a>
      <a href="#education">Education</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <main id="top">
    <section class="hero" aria-labelledby="hero-title">
      <div class="identity">
        <div class="portraitFrame">
          <img class="portrait" src="/assets/profile.jpg" :alt="`Portrait of ${profile.name}`" />
        </div>
        <h1 id="hero-title"><span>{{ firstName }}</span> <span>{{ lastName }}</span></h1>
      </div>
      <p class="intro">{{ profile.summary }}</p>
      <p class="heroLinks">
        <a v-for="link in profile.links" :key="link.href" :href="link.href" target="_blank" rel="noreferrer">{{ link.label }}</a>
      </p>
      <figure class="game">
        <iframe
          :src="heroGame.embed"
          :title="`${heroGame.name}, playable in the page`"
          loading="lazy"
          allow="fullscreen"
        ></iframe>
        <figcaption>
          {{ heroGame.name }}, my browser game. Play it here, or
          <a :href="heroGame.href" target="_blank" rel="noreferrer">open it in a new tab</a>.
          <!-- JT-2027/01/01 - mention the official release of the survival rpg -->
          The survival RPG that followed it is
          <a :href="heroGame.release" target="_blank" rel="noreferrer">out now on itch.io</a>.
        </figcaption>
      </figure>
    </section>

    <section id="experience" class="ledger" aria-labelledby="experience-title">
      <h2 id="experience-title">Work</h2>
      <div class="rows">
        <article v-for="job in workExperience" :key="job.company" class="row job">
          <p class="period" :title="job.period">{{ job.shortPeriod }}</p>
          <div>
            <h3>{{ job.company }}</h3>
            <p class="roles">{{ job.rolesText }}</p>
            <p class="summary">{{ job.summary }}</p>
          </div>
        </article>
      </div>
    </section>

    <section id="projects" class="ledger" aria-labelledby="projects-title">
      <h2 id="projects-title">Projects</h2>
      <div class="rows">
        <article v-for="project in projects" :key="project.name" class="row">
          <h3>{{ project.name }}<span class="type">, {{ project.type }}</span></h3>
          <p class="summary">{{ project.summary }}</p>
          <p class="stack">Built with {{ project.stack.join(", ") }}.</p>
          <!-- JT-2027/01/01 - show the itch.io widget for officially released games -->
          <iframe
            v-if="project.releaseWidget"
            class="releaseWidget"
            :src="project.releaseWidget"
            :title="`${project.name} on itch.io`"
            width="552"
            height="167"
            loading="lazy"
          ></iframe>
          <ul v-if="project.release || project.link || project.repository || project.post" class="proof" role="list">
            <li v-if="project.release">
              <span class="tick" aria-hidden="true">✓</span>
              <a :href="project.release" target="_blank" rel="noreferrer">Official release<span class="visuallyHidden">, {{ project.name }}</span></a>
            </li>
            <li v-if="project.link">
              <span class="tick" aria-hidden="true">✓</span>
              <a :href="project.link" target="_blank" rel="noreferrer">{{ project.linkLabel || "Live demo" }}<span class="visuallyHidden">, {{ project.name }}</span></a>
            </li>
            <li v-if="project.repository">
              <span class="tick" aria-hidden="true">✓</span>
              <a :href="project.repository" target="_blank" rel="noreferrer">Source<span class="visuallyHidden">, {{ project.name }}</span></a>
            </li>
            <li v-if="project.post">
              <span class="tick" aria-hidden="true">✓</span>
              <button type="button" class="linkButton" @click="showPost(project.post)">{{ postLabel(project.post) }}<span class="visuallyHidden">, {{ project.name }}</span></button>
            </li>
          </ul>
        </article>
        <p class="row legend">
          <span class="tick" role="img" aria-label="A tick">✓</span>
          marks work you can check yourself: a live demo, public source code, or a dated public post.
        </p>
      </div>
    </section>

    <section class="ledger" aria-labelledby="tools-title">
      <h2 id="tools-title">Tools</h2>
      <dl class="rows">
        <div v-for="group in technicalSkills" :key="group.category" class="row toolRow">
          <dt>{{ group.category }}</dt>
          <dd>{{ group.skills.join(", ") }}</dd>
        </div>
      </dl>
    </section>

    <section id="writing" class="ledger" aria-labelledby="writing-title">
      <h2 id="writing-title">Writing</h2>
      <div class="rows">
        <article v-for="item in writingItems" :key="item.title" class="row">
          <h3><a :href="item.link" target="_blank" rel="noreferrer">{{ item.title }}</a></h3>
          <p class="meta">{{ item.platform }}</p>
          <p class="summary">{{ item.summary }}</p>
        </article>
      </div>
    </section>

    <section id="posts" ref="postsSection" class="ledger" aria-labelledby="posts-title">
      <h2 id="posts-title" ref="postsHeading" tabindex="-1">Public posts</h2>
      <div class="rows">
        <div class="row">
          <p class="postsIntro">Screenshots of my public Facebook posts, kept as dated proof of when each project was first shown.</p>
          <div class="postViewer">
            <ul class="postList" role="list">
              <li v-for="(item, index) in evidenceItems" :key="item.image">
                <button
                  type="button"
                  class="postButton"
                  :aria-current="index === selectedEvidence ? 'true' : null"
                  @click="selectedEvidence = index"
                >
                  <span class="tick" aria-hidden="true">✓</span>
                  <span class="postDate">{{ item.date }}</span> <span class="postCaption">{{ item.caption }}</span>
                </button>
              </li>
            </ul>
            <div>
              <figure class="postFigure">
                <img :src="currentEvidence.image" :alt="`Screenshot of my public Facebook post from ${currentEvidence.date}`" />
                <figcaption aria-live="polite">{{ currentEvidence.date }}, {{ currentEvidence.caption }}</figcaption>
              </figure>
              <div class="postNav">
                <button type="button" class="linkButton" @click="moveEvidence(-1)">Previous</button>
                <button type="button" class="linkButton" @click="moveEvidence(1)">Next</button>
                <span>{{ selectedEvidence + 1 }} of {{ evidenceItems.length }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="training" class="ledger" aria-labelledby="training-title">
      <h2 id="training-title">Training</h2>
      <div class="rows">
        <div class="tableWrap">
          <table class="trainingTable">
            <caption class="visuallyHidden">Training and certifications</caption>
            <thead>
              <tr>
                <th scope="col">Date</th>
                <th scope="col">Course</th>
                <th scope="col">Provider</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="training in trainings" :key="training.title">
                <td class="date">{{ training.date }}</td>
                <th scope="row">
                  {{ training.title }}
                  <span v-if="training.hours" class="hours">({{ training.hours }} hours)</span>
                </th>
                <td>{{ training.provider }}</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <section id="education" class="ledger" aria-labelledby="education-title">
      <h2 id="education-title">Education</h2>
      <div class="rows">
        <article v-for="item in education" :key="item.degree" class="row">
          <h3>{{ item.degree }}</h3>
          <p class="school">{{ item.school }}</p>
          <p class="summary muted">{{ item.focus }}</p>
        </article>
      </div>
    </section>

    <section id="contact" class="ledger" aria-labelledby="contact-title">
      <h2 id="contact-title">Contact</h2>
      <div class="rows">
        <div class="row">
          <p class="summary">I'm open to application development and full-stack roles. You can find my code and contact details on GitHub.</p>
          <p class="contactLink"><a href="https://github.com/josephntiotangco" target="_blank" rel="noreferrer">github.com/josephntiotangco</a></p>
        </div>
      </div>
    </section>
  </main>

  <footer class="footer">
    <span>{{ profile.name }}</span>
    <span>Built with Vue and Vite</span>
  </footer>
</template>
