<script setup>
import { computed, ref } from "vue";

const profile = {
  name: "Joseph Nunag-Tiotangco",
  role: "Software Engineer",
  // summary:
  //   "Software Engineer experienced in business application development, system enhancement, API and database-backed workflows, production support, and full-stack project implementation. My background in audit and business analysis gives me a stronger ability to understand business rules, trace issues, and build practical software solutions.",
  //JT-2026/11/23 - write the profile summary in first person
  // summary:
  //   "I’m a software engineer with experience in business application development, system enhancement, API and database-backed workflows, production support, and full-stack projects. My background in audit and business analysis helps me understand business rules, trace issues, and build practical solutions.",
  //JT-2026/12/02 - summarize the audit background and engineering work
  summary:
    "My audit background helps me turn business rules into working features and trace production issues.",
  links: [
    {
      label: "GitHub",
      href: "https://github.com/josephntiotangco"
    },
    {
      label: "ATOP Demo",
      href: "https://auditortimeoutputprogress.vercel.app/"
    },
    {
      label: "KFPT Demo",
      href: "https://kfpt-web.vercel.app/"
    },
    //JT-2026/12/02 - add the pinoy struggle game to the hero links
    {
      label: "Play Pinoy Struggle",
      href: "https://pinoy-struggle.jnt-side.quest"
    }
  ]
};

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

//JT-2026/10/03 - group verified technical skills for quick portfolio scanning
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

const workExperience = [
  {
    company: "Iripple Inc.",
    period: "March 2019 - Present",
    roles: [
      "Business Analyst",
      "Senior Business Analyst",
      "Senior Software Developer",
      "Software Engineer"
    ],
    // summary:
    //   "Current Software Engineer role after progressing from business analysis into software development. Work includes POS systems, ERP integration, API support, client enhancements, production issue fixing, deployment support, user acceptance testing, and business-rule implementation."
    //JT-2026/12/02 - highlight retail engineering responsibilities
    summary: "Develop and support POS software, ERP integrations, and APIs. Deliver client enhancements and support testing and deployments."
  },
  {
    company: "Eastern Telecommunications Philippines Inc.",
    period: "March 2018 - March 2019",
    roles: ["Auditor III"],
    // summary:
    //   "Handled operations audit, process review, audit planning, SAP MM utilization review, customer activation review, billing systems, and inventory systems post-implementation review."
    //JT-2026/12/02 - summarize operations and systems audit work
    summary: "Audited operations and reviewed SAP MM, customer activation, billing, and inventory systems."
  },
  {
    company: "Puregold Price Club Inc.",
    period: "August 2013 - March 2018",
    roles: ["Audit Assistant", "Junior Auditor", "Internal Audit roles"],
    // summary:
    //   "Built foundation in information systems audit, data integrity review, access control review, SDLC quality assurance, process automation, audit supervision, and documentation."
    //JT-2026/12/02 - summarize systems audit and quality assurance work
    summary: "Reviewed IT controls and data integrity, tested system changes, and automated audit workflows."
  }
];

const projects = [
  {
    name: "ATOP - Auditor Time Output Progress",
    type: "Full-stack audit workflow",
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
    type: "E-commerce web system",
    stack: ["ASP.NET Core", "Vue", "Pinia", "Axios", "SQL Server"],
    // summary:
    //   "Backend API and frontend web application covering products, categories, cart, orders, authentication, password reset, email confirmation, and order management.",
    //JT-2026/12/02 - summarize the storefront and order workflow
    summary: "Online storefront with a product catalog, cart, customer accounts, and order management.",
    link: "https://kfpt-web.vercel.app/"
  },
  {
    name: "FriendLy Ice Breaker",
    type: "Cross-platform mobile app",
    stack: [".NET MAUI", "C#", "XAML", "Local JSON"],
    // summary:
    //   "Bilingual mobile app with English and Filipino randomized conversation prompts, local question banks, language selection, and mobile-first UI flow."
    //JT-2026/12/02 - highlight bilingual conversation prompts
    summary: "Mobile app with randomized conversation starters in English and Filipino."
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
    type: "Mobile scanner",
    stack: [".NET MAUI", "ZXing.Net.Maui", "Camera API"],
    // summary:
    //   "QR scanning utility that detects QR values through the camera, displays scanned results, opens valid links, and supports reset behavior."
    //JT-2026/12/02 - summarize scanning and opening links
    summary: "Scans QR codes and opens valid links from the results."
  },
  //JT-2026/11/16 - add godot classic ro client project
  {
    name: "Classic RO Godot Client",
    type: "Game development prototype",
    stack: ["Godot 4.7", "C#", ".NET 8", "rAthena", "Shaders"],
    // summary:
    //   "Experimental classic MMORPG client built with Godot and C#, featuring local rAthena connectivity, character selection, map loading, NPC interaction, chat, and HUD workflows.",
    //JT-2026/12/02 - summarize the playable prototype features
    summary: "Experimental MMORPG client with character selection, map loading, NPC interactions, and chat on a local rAthena server.",
    link: "https://github.com/josephntiotangco/godot-classicro",
    linkLabel: "View source on GitHub"
  },
  //JT-2026/11/19 - add pinoy struggle browser game project with preview
  {
    name: "Pinoy Struggle",
    //JT-2026/11/23 - mark pinoy struggle as the featured project
    featured: true,
    type: "Browser arcade fighting game",
    stack: ["JavaScript", "HTML5", "CSS3", "Responsive Touch Controls"],
    // summary:
    //   "Single-player arcade fighter set in Tondo, Manila, where players control Juan through nine challengers using keyboard or mobile touch controls.",
    //JT-2026/11/23 - set the game description in the philippines instead of tondo, manila
    // summary:
    //   "Single-player arcade fighter set in the Philippines, where players control Juan through nine challengers using keyboard or mobile touch controls.",
    //JT-2026/12/02 - describe the expanded roster and three game modes
    summary:
      "Browser arcade game set in the Philippines with five playable fighters. Face 25 Arena opponents, clear 36 Survival waves across 12 arenas, or play the nine-chapter Street Run solo or in local two-player co-op. Includes online leaderboards.",
    link: "https://pinoy-struggle.vercel.app/",
    linkLabel: "Play game",
    repository: "https://github.com/josephntiotangco/pinoy-struggle",
    embed: "https://pinoy-struggle.vercel.app/"
  }
];

const trainings = [
  //JT-2026/09/30 - add ai champion recognition credential
  {
    title: "AI Champion",
    // meta: "iRipple Inc. - Certificate of Recognition",
    //JT-2026/10/01 - add recognition month for credential ordering
    meta: "iRipple Inc. - Certificate of Recognition - September 2026",
    // focus:
    //   "Recognized for AI fluency, innovative use of artificial intelligence, and applying AI to improve productivity and create meaningful organizational impact."
    //JT-2026/12/02 - summarize the workplace ai recognition
    focus: "Recognized for applying AI to improve workplace productivity."
  },
  //JT-2026/10/03 - add net maui mobile development course credential
  {
    title: "Build Mobile Apps with .NET MAUI, C#, and XAML",
    meta: "Udemy - October 2026 - 8.5 hours",
    // focus:
    //   "Cross-platform mobile application development using .NET MAUI, C#, and XAML."
    //JT-2026/12/02 - avoid repeating the tools named in the course title
    focus: "Cross-platform mobile app development."
  },
  //JT-2026/10/01 - add blazor net 9 course credential
  {
    title: "Blazor - The Complete Guide [.NET 9] [2025] [E-commerce]",
    meta: "Udemy - October 2026 - 11 hours",
    // focus:
    //   "Blazor and .NET 9 application development with e-commerce implementation concepts."
    //JT-2026/12/02 - summarize the practical course focus
    focus: "Building an online storefront."
  },
  {
    title: "Foundational C# with Microsoft",
    meta: "freeCodeCamp / Microsoft - 2025",
    focus: "C# fundamentals and .NET development foundation"
  },
  {
    title: "Vue 3 and .NET Full-Stack Real World App",
    meta: "Udemy - 2025",
    focus: "Vue frontend, .NET backend, and full-stack application workflow"
  },
  {
    title: "MS Tech Sessions - Xamarin Hands-On Session",
    meta: "Mobile .NET Developers Philippines - 2020",
    focus: "Mobile development exposure within the .NET ecosystem"
  },
  {
    title: "Business Analysis",
    meta: "Mapua University - 2018",
    focus: "Requirements analysis, documentation, and process understanding"
  },
  {
    title: "IT Project Management",
    meta: "BusinessCoach Inc. - 2018",
    focus: "Project coordination, planning, and implementation support"
  },
  {
    title: "Innovative Thinking System Workshop",
    meta: "ACG Human Capital Solutions Corporation - 2018",
    focus: "Structured problem solving, creative thinking, and process improvement"
  },
  {
    title: "Networking with Windows Active Server",
    meta: "CNCTC - 2015",
    focus: "Networking and server administration foundation"
  },
  {
    title: "PC Troubleshooting and Networking",
    meta: "Microcadd - 2015",
    focus: "Computer hardware, troubleshooting, and networking fundamentals"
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

const evidenceItems = [
  {
    image: "/assets/fb-nov-2021.jpg",
    caption: "Early desktop application post"
  },
  {
    image: "/assets/fb-aug-2025.jpg",
    caption: "QR and free website project post"
  },
  {
    image: "/assets/fb-jul-2025.jpg",
    caption: "KFPT web application public post"
  },
  {
    image: "/assets/fb-oct-2025.jpg",
    caption: "Desktop application memory post"
  },
  {
    image: "/assets/fb-apr-2026.jpg",
    caption: "FriendLy Ice Breaker mobile app post"
  }
];

//JT-2026/08/11 - add public writing evidence to support the career transition timeline
const writingItems = [
  {
    title: "From Internal Auditor to Software Engineer",
    platform: "DEV Community - August 2020",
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
</script>

<template>
  <header class="topbar">
    <a class="brand" href="#top" aria-label="Joseph Nunag-Tiotangco portfolio">
      <!-- <span class="brandMark">JT</span> -->
      <!-- JT-2026/08/13 - use personal logo as the portfolio brand mark -->
      <img class="brandMark" src="/assets/jt-logo-192.png" alt="" aria-hidden="true" />
      <span>{{ profile.name }}</span>
    </a>
    <nav class="nav" aria-label="Primary navigation">
      <a href="#experience">Experience</a>
      <a href="#projects">Projects</a>
      <a href="#writing">Writing</a>
      <a href="#evidence">Evidence</a>
      <a href="#training">Training</a>
      <a href="#education">Education</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <main id="top">
    <section class="hero" aria-labelledby="hero-title">
      <div class="heroCopy">
        <p class="eyebrow">{{ profile.role }}</p>
        <!-- <h1 id="hero-title">Software Engineer building practical business applications and full-stack systems.</h1> -->
        <!-- JT-2026/11/23 - lead with concrete work instead of repeating the job title -->
        <!-- <h1 id="hero-title">I build and support business software, from POS and ERP integrations to full-stack web apps and the browser game Pinoy Struggle.</h1> -->
        <!-- JT-2026/12/02 - shorten the headline while keeping the featured game -->
        <h1 id="hero-title">I build business software and Pinoy Struggle, a browser game.</h1>
        <p class="heroText">{{ profile.summary }}</p>
        <div class="roleStrip" aria-label="Software engineering focus areas">
          <!-- <span>Current Software Engineer</span> -->
          <!-- JT-2026/11/23 - replace the repeated job title with a concrete focus area -->
          <span>POS and ERP integration</span>
          <!-- <span>.NET and Vue</span> -->
          <!-- JT-2026/12/02 - name the capability instead of the frameworks -->
          <span>Full-stack web apps</span>
          <span>API and database workflows</span>
          <span>Production support</span>
        </div>
        <div class="heroActions" aria-label="Profile links">
          <a
            v-for="link in profile.links"
            :key="link.href"
            class="button"
            :class="{ primary: link.label === 'GitHub' }"
            :href="link.href"
            target="_blank"
            rel="noreferrer"
          >
            {{ link.label }}
          </a>
        </div>
      </div>

      <aside class="profileCard" aria-label="Profile summary">
        <img src="/assets/profile.jpg" :alt="`Portrait of ${profile.name}`" />
        <div>
          <h2>{{ profile.name }}</h2>
          <p>
            <!-- Software Engineer working on .NET, Vue, APIs, system enhancements, and production support. -->
            <!-- JT-2026/10/03 - align profile summary with the broader engineering headline -->
            <!-- Software Engineer building practical business applications, full-stack systems, and reliable operational workflows. -->
            <!-- JT-2026/11/23 - state the experience span instead of repeating the headline -->
            Over a decade across internal audit, business analysis, and software development.
          </p>
        </div>
      </aside>
    </section>

    <section class="section" aria-labelledby="capability-title">
      <div class="sectionHeading">
        <!-- <p class="eyebrow">Capability</p> -->
        <!-- <h2 id="capability-title">Technical capability grounded in workplace execution.</h2> -->
        <!-- JT-2026/11/23 - use a plain heading for the capability section -->
        <!-- <h2 id="capability-title">What I do day to day</h2> -->
        <!-- JT-2026/12/02 - use one capability heading -->
        <h2 id="capability-title">Capabilities</h2>
      </div>
      <div class="capabilityGrid">
        <article v-for="capability in capabilities" :key="capability.title">
          <h3>{{ capability.title }}</h3>
          <p>{{ capability.details }}</p>
        </article>
      </div>
      <!-- JT-2026/10/03 - display categorized technical skills below capability summaries -->
      <div class="technicalSkillsPanel" aria-labelledby="technical-skills-title">
        <div class="technicalSkillsHeading">
          <!-- <p class="eyebrow">Technical Skills</p> -->
          <!-- <h3 id="technical-skills-title">Tools and technologies used across projects and workplace delivery.</h3> -->
          <!-- JT-2026/11/23 - shorten the skills heading -->
          <!-- <h3 id="technical-skills-title">What I work with</h3> -->
          <!-- JT-2026/12/02 - use one skills heading -->
          <h3 id="technical-skills-title">Technical Skills</h3>
        </div>
        <div class="technicalSkillsGrid">
          <section v-for="skillGroup in technicalSkills" :key="skillGroup.category" class="technicalSkillGroup">
            <h4>{{ skillGroup.category }}</h4>
            <ul class="technicalSkillList">
              <li v-for="skill in skillGroup.skills" :key="skill">{{ skill }}</li>
            </ul>
          </section>
        </div>
      </div>
    </section>

    <section id="experience" class="section muted" aria-labelledby="experience-title">
      <div class="sectionHeading">
        <!-- <p class="eyebrow">Work Experience</p> -->
        <!-- <h2 id="experience-title">Software engineering role strengthened by audit and business analysis experience.</h2> -->
        <!-- JT-2026/11/23 - describe the career path in plain words -->
        <!-- <h2 id="experience-title">From auditing systems to building them</h2> -->
        <!-- JT-2026/12/02 - use one experience heading -->
        <h2 id="experience-title">Work Experience</h2>
      </div>
      <div class="timeline">
        <article v-for="job in workExperience" :key="job.company" class="timelineItem">
          <div>
            <p class="period">{{ job.period }}</p>
            <h3>{{ job.company }}</h3>
            <p class="roles">{{ job.roles.join(" / ") }}</p>
          </div>
          <p>{{ job.summary }}</p>
        </article>
      </div>
    </section>

    <section id="projects" class="section" aria-labelledby="projects-title">
      <div class="sectionHeading">
        <!-- <p class="eyebrow">Selected Projects</p> -->
        <!-- <h2 id="projects-title">Side projects and deployed applications.</h2> -->
        <!-- JT-2026/11/23 - use a plain heading for the projects section -->
        <!-- <h2 id="projects-title">Things I’ve built</h2> -->
        <!-- JT-2026/12/02 - use one projects heading -->
        <h2 id="projects-title">Selected Projects</h2>
      </div>
      <div class="projects">
        <!-- <article v-for="project in projects" :key="project.name" class="project"> -->
        <!-- JT-2026/11/23 - let a project be marked as featured -->
        <article v-for="project in projects" :key="project.name" class="project" :class="{ featured: project.featured }">
          <!-- JT-2026/11/23 - label the featured project -->
          <p v-if="project.featured" class="projectFeatured">Featured project</p>
          <p class="projectType">{{ project.type }}</p>
          <h3>{{ project.name }}</h3>
          <!-- JT-2026/11/19 - embed an optional live project preview -->
          <iframe
            v-if="project.embed"
            class="projectEmbed"
            :src="project.embed"
            :title="`${project.name} live preview`"
            loading="lazy"
            allow="fullscreen"
          ></iframe>
          <p>{{ project.summary }}</p>
          <ul>
            <li v-for="item in project.stack" :key="item">{{ item }}</li>
          </ul>
          <a v-if="project.link" :href="project.link" target="_blank" rel="noreferrer">
            <!-- View deployed app -->
            <!-- JT-2026/11/19 - use project-specific link labels -->
            {{ project.linkLabel || "View deployed app" }}
          </a>
          <a v-if="project.repository" :href="project.repository" target="_blank" rel="noreferrer">View source on GitHub</a>
        </article>
      </div>
    </section>

    <section id="writing" class="section" aria-labelledby="writing-title">
      <div class="sectionHeading">
        <!-- <p class="eyebrow">Writing</p> -->
        <!-- <h2 id="writing-title">Public writing that supports my software engineering journey.</h2> -->
        <!-- JT-2026/11/23 - use a plain heading for the writing section -->
        <!-- <h2 id="writing-title">Writing about the career switch</h2> -->
        <!-- JT-2026/12/02 - use one writing heading -->
        <h2 id="writing-title">Writing</h2>
      </div>
      <div class="writingGrid">
        <article v-for="item in writingItems" :key="item.title" class="writingItem">
          <p class="writingMeta">{{ item.platform }}</p>
          <h3>{{ item.title }}</h3>
          <p>{{ item.summary }}</p>
          <a :href="item.link" target="_blank" rel="noreferrer">
            Read article
          </a>
        </article>
      </div>
    </section>

    <section id="evidence" class="section muted" aria-labelledby="evidence-title">
      <div class="sectionHeading">
        <!-- <p class="eyebrow">Public Evidence</p> -->
        <!-- <h2 id="evidence-title">Repository, deployed apps, and public project timeline.</h2> -->
        <!-- JT-2026/11/23 - use a plain heading for the evidence section -->
        <!-- <h2 id="evidence-title">Where to verify the work</h2> -->
        <!-- JT-2026/12/02 - name the links and posts directly -->
        <h2 id="evidence-title">Project Links & Posts</h2>
      </div>
      <div class="evidenceLayout">
        <div class="evidenceCopy">
          <!-- <p>
            These links and selected public posts support the timeline and authenticity of project
            work. They are presented as professional portfolio evidence and public project references.
          </p> -->
          <!-- JT-2026/11/23 - explain the evidence links in plain words -->
          <!-- <p>
            The links here go to my live apps and code. The posts show when each project was first
            shared in public.
          </p> -->
          <dl class="linkList">
            <div>
              <dt>GitHub</dt>
              <dd>
                <a href="https://github.com/josephntiotangco" target="_blank" rel="noreferrer">
                  github.com/josephntiotangco
                </a>
              </dd>
            </div>
            <div>
              <dt>KFPT Web</dt>
              <dd>
                <a href="https://kfpt-web.vercel.app/" target="_blank" rel="noreferrer">
                  kfpt-web.vercel.app
                </a>
              </dd>
            </div>
            <div>
              <dt>ATOP</dt>
              <dd>
                <a
                  href="https://auditortimeoutputprogress.vercel.app/"
                  target="_blank"
                  rel="noreferrer"
                >
                  auditortimeoutputprogress.vercel.app
                </a>
              </dd>
            </div>
          </dl>
        </div>

        <div class="evidenceGallery" aria-label="Selected public project posts">
          <button type="button" aria-label="Previous evidence" @click="moveEvidence(-1)">‹</button>
          <figure>
            <img :src="currentEvidence.image" :alt="currentEvidence.caption" />
            <figcaption>{{ currentEvidence.caption }}</figcaption>
          </figure>
          <button type="button" aria-label="Next evidence" @click="moveEvidence(1)">›</button>
        </div>
      </div>
    </section>

    <section id="training" class="section" aria-labelledby="training-title">
      <div class="sectionHeading">
        <!-- <p class="eyebrow">Training & Certifications</p> -->
        <!-- <h2 id="training-title">Selected learning that supports my engineering practice.</h2> -->
        <!-- JT-2026/11/23 - use a plain heading for the training section -->
        <!-- <h2 id="training-title">Courses and certifications</h2> -->
        <!-- JT-2026/12/02 - use one training heading -->
        <h2 id="training-title">Training & Certifications</h2>
      </div>
      <div class="trainingGrid">
        <article v-for="training in trainings" :key="training.title" class="trainingItem">
          <div>
            <h3>{{ training.title }}</h3>
            <p class="trainingMeta">{{ training.meta }}</p>
          </div>
          <p>{{ training.focus }}</p>
        </article>
      </div>
    </section>

    <section id="education" class="section muted" aria-labelledby="education-title">
      <div class="sectionHeading">
        <!-- <p class="eyebrow">Education</p> -->
        <!-- <h2 id="education-title">Academic background that supports my software engineering path.</h2> -->
        <!-- JT-2026/11/23 - use a plain heading for the education section -->
        <!-- <h2 id="education-title">Where I studied</h2> -->
        <!-- JT-2026/12/02 - use one education heading -->
        <h2 id="education-title">Education</h2>
      </div>
      <div class="educationGrid">
        <article v-for="item in education" :key="item.degree" class="educationItem">
          <p class="educationSchool">{{ item.school }}</p>
          <h3>{{ item.degree }}</h3>
          <p>{{ item.focus }}</p>
        </article>
      </div>
    </section>

    <section id="contact" class="section closingSection" aria-labelledby="contact-title">
      <div class="sectionHeading">
        <p class="eyebrow">Contact</p>
        <!-- <h2 id="contact-title">Software Engineer open to application development and full-stack opportunities.</h2> -->
        <!-- JT-2026/11/23 - state availability directly -->
        <h2 id="contact-title">Open to application development and full-stack roles</h2>
      </div>
      <div class="closing">
        <!-- <p>
          This portfolio highlights my software engineering experience in business applications,
          APIs, frontend development, mobile utilities, database-backed workflows, and systems support.
        </p> -->
        <!-- JT-2026/11/23 - shorten the closing paragraph -->
        <!-- <p>
          This site covers my work in business applications, APIs, frontend, mobile, and systems
          support. Live demos and source code are linked where available.
        </p> -->
        <a class="button primary" href="https://github.com/josephntiotangco" target="_blank" rel="noreferrer">
          <!-- Review GitHub -->
          <!-- JT-2026/11/23 - use a more direct button label -->
          See my GitHub
        </a>
      </div>
    </section>
  </main>

  <footer>
    <span>{{ profile.name }}</span>
    <!-- <span>Software Engineering Portfolio</span> -->
    <!-- JT-2026/11/23 - drop the repeated job title from the footer -->
    <span>Portfolio</span>
  </footer>
</template>
