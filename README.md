<script>
    (function () {
      'use strict';

      // =========================================================================
      // 1. APPLICATION STATE & RESUME DATA
      // =========================================================================
      const appState = {
        lang: 'en',
        speaking: false,
        automationMode: 'none', // 'none' | 'fullTour' | 'lifecycle' | 'kpis'
        autoStepIdx: 0,
        fallbackTimer: null,
        chapterIdx: 0,
        currentStageIdx: 0,
        listening: false,
        recognition: null,
        photoMode: 'portrait',
        toastTimer: null,
        mouthEnergy: 0
      };

      const SPEECH_LOCALES = {
        en: 'en-IN',
        ta: 'ta-IN',
        te: 'te-IN',
        hi: 'hi-IN',
        mr: 'mr-IN',
        kn: 'kn-IN',
        ml: 'ml-IN',
        bn: 'bn-IN',
        es: 'es-ES',
        fr: 'fr-FR',
        de: 'de-DE',
        ja: 'ja-JP',
        ar: 'ar-SA'
      };

      const I18N = {
        en: {
          headerSub: 'ERP Implementation Engineer | Cloud ERP Solutions',
          navSummary: 'Summary',
          navLifecycle: 'Lifecycle',
          navImpact: 'Achievements',
          navExperience: 'Experience',
          navSkills: 'Skills',
          navCredentials: 'Education',
          navContact: 'Contact',
          voiceBtn: 'Voice Cmd',
          narrateBtn: 'Narrate',
          viewCv: 'View CV',
          downloadCv: 'Download CV',
          startTour: 'Start Full Auto-Tour',
          stopTour: 'Pause Auto-Tour',
          stopBtn: 'Stop',
          speedLabel: 'Speed:',
          saveOfflineBtn: 'Save Offline HTML',
          cmdBarLabel: 'Voice Commands (Speak or Click):',
          presenterBadge: 'Vijay • 1st-Person AI Presenter',
          heroKicker: 'Enterprise ERP & Cloud Solutions',
          heroTitle: 'ERP Implementation Engineer',
          heroDesc: 'End-to-End ERP Implementation Lifecycle, CXO Engagement, Solution Consulting, User Training & Go-Live Support across Construction, EPC, Infrastructure, Manufacturing, Solar, Railway & Real Estate for India.',
          snapshotTitle: 'Resume At A Glance',
          summaryKicker: 'Executive Profile',
          summaryHeading: 'Professional Summary',
          summaryBody: 'ERP Implementation Professional with 4+ years of experience in ERP, SaaS, and Cloud-based solutions, successfully delivered Implementation responsibilities. Skilled in the complete Implementation Lifecycle and support Lead Generation, CXO Engagement, Product Demonstrations, Solution Consulting, Negotiation, and Deal Closure, along with end-to-end ERP Implementation, User Training, and Go-Live Support. Achieved 3+ Crore in revenue and successfully deployed 2+ consultants through Staff Augmentation. Strong expertise in client relationship management.',
          industryLabel: 'End-to-End ERP Implementation Lifecycle Across India',
          lifecycleKicker: 'ERP Delivery Lifecycle • Button-by-Button AI Automation',
          lifecycleHeading: 'Discover → Design → Build → Test → Deploy → Support → Optimize',
          autoPlayStages: 'Auto-Play All 7 Stages',
          achKicker: 'Key Achievements & KPIs',
          achHeading: 'Revenue, Go-Live & Delivery Impact',
          narrateAllKpis: 'Auto-Narrate All KPIs',
          achCard1: 'Generated 1 Crore in revenue at Strategic ERP India (2025-2026) through enterprise ERP software sales and Implementation go-live.',
          achCard2: 'Delivered 2 Crore in go-live revenue at Nway ERP Technologies by driving new business acquisition and client relationships.',
          achCard3: 'Achieved a combined go-live revenue of over 3 Crore across ERP Training, consistently exceeding business growth objectives.',
          achCard4: '4+ years ERP experience, deployed 2+ consultants through Staff Augmentation, and closed 4+ Managed Service deals.',
          expKicker: 'Professional Experience',
          expHeading: 'Enterprise Implementation Roles',
          skillsKicker: 'Technical & Non-Tech Skills',
          skillsHeading: 'Platform, Programming & Office Capabilities',
          techHeading: 'Technical Skills',
          nonTechHeading: 'Non-Tech Skills & Office 365',
          certKicker: 'Certifications',
          certHeading: 'Certifications',
          eduKicker: 'Education',
          eduHeading: 'Education'
        },
        ta: {
          headerSub: 'ERP Implementation Engineer | Cloud ERP Solutions',
          navSummary: 'சுருக்கம்',
          navLifecycle: 'செயல்முறை',
          navImpact: 'சாதனைகள்',
          navExperience: 'அனுபவம்',
          navSkills: 'திறன்கள்',
          navCredentials: 'கல்வி',
          navContact: 'தொடர்பு',
          voiceBtn: 'குரல் கட்டளை',
          narrateBtn: 'விவரிப்பு',
          viewCv: 'CV காண்க',
          downloadCv: 'CV பதிவிறக்கம்',
          startTour: 'முழு ஆட்டோ-டூர் தொடங்கு',
          stopTour: 'ஆட்டோ-டூர் நிறுத்து',
          stopBtn: 'நிறுத்து',
          speedLabel: 'வேகம்:',
          saveOfflineBtn: 'ஆஃப்லைன் HTML சேமி',
          cmdBarLabel: 'குரல் கட்டளைகள் (பேசவும் அல்லது கிளிக் செய்யவும்):',
          presenterBadge: 'விஜய் • AI முதன்மை உரையாளர்'
        },
        te: {
          headerSub: 'ERP Implementation Engineer | Cloud ERP Solutions',
          navSummary: 'సారాంశం',
          navLifecycle: 'లైఫ్‌సైకిల్',
          navImpact: 'విజయాలు',
          navExperience: 'అనుభవం',
          navSkills: 'నైపుణ్యాలు',
          navCredentials: 'విద్య',
          navContact: 'సంప్రదించండి',
          voiceBtn: 'వాయిస్ కమాండ్',
          narrateBtn: 'వివరణ',
          viewCv: 'CV చూడండి',
          downloadCv: 'CV డౌన్‌లోడ్',
          startTour: 'పూర్తి ఆటో-టూర్ ప్రారంభించండి',
          stopTour: 'ఆటో-టూర్ ఆపండి',
          stopBtn: 'ఆపు',
          speedLabel: 'వేగం:',
          saveOfflineBtn: 'ఆఫ్‌లైన్ HTML సేవ్',
          cmdBarLabel: 'వాయిస్ కమాండ్స్ (మాట్లాడండి లేదా క్లిక్ చేయండి):',
          presenterBadge: 'విజయ్ • AI ప్రజెంటర్'
        },
        hi: {
          headerSub: 'ERP Implementation Engineer | Cloud ERP Solutions',
          navSummary: 'सारांश',
          navLifecycle: 'लाइफसाइकिल',
          navImpact: 'उपलब्धियां',
          navExperience: 'अनुभव',
          navSkills: 'कौशल',
          navCredentials: 'शिक्षा',
          navContact: 'संपर्क',
          voiceBtn: 'वॉइस कमांड',
          narrateBtn: 'वर्णन',
          viewCv: 'CV देखें',
          downloadCv: 'CV डाउनलोड',
          startTour: 'फुल ऑटो-टूर शुरू करें',
          stopTour: 'ऑटो-टूर रोकें',
          stopBtn: 'रोकें',
          speedLabel: 'गति:',
          saveOfflineBtn: 'ऑफ़लाइन HTML सहेजें',
          cmdBarLabel: 'वॉइस कमांड (बोलें या क्लिक करें):',
          presenterBadge: 'विजय • AI प्रेजेंटर'
        },
        mr: { narrateBtn: 'वर्णन', viewCv: 'CV पहा', downloadCv: 'CV डाउनलोड', startTour: 'ऑटो-टूर सुरू करा', stopTour: 'ऑटो-टूर थांबवा', stopBtn: 'थांबवा' },
        kn: { narrateBtn: 'ವಿವರಣೆ', viewCv: 'CV ವೀಕ್ಷಿಸಿ', downloadCv: 'CV ಡೌನ್‌ಲೋಡ್', startTour: 'ಆಟೋ-ಟೂರ್ ಪ್ರಾರಂಭಿಸಿ', stopTour: 'ಆಟೋ-ಟೂರ್ ನಿಲ್ಲಿಸಿ', stopBtn: 'ನಿಲ್ಲಿಸಿ' },
        ml: { narrateBtn: 'വിവരണം', viewCv: 'CV കാണുക', downloadCv: 'CV ഡൗൺലോഡ്', startTour: 'ഓട്ടോ-ടൂർ ആരംഭിക്കുക', stopTour: 'ഓട്ടോ-ടൂർ നിർത്തുക', stopBtn: 'നിർത്തുക' },
        bn: { narrateBtn: 'বর্ণনা', viewCv: 'CV দেখুন', downloadCv: 'CV ডাউনলোড', startTour: 'অটো-ট্যুর শুরু করুন', stopTour: 'অটো-ট্যুর থামান', stopBtn: 'থামান' },
        es: { narrateBtn: 'Narrar', viewCv: 'Ver CV', downloadCv: 'Descargar CV', startTour: 'Iniciar Auto-Tour', stopTour: 'Pausar Auto-Tour', stopBtn: 'Detener' },
        fr: { narrateBtn: 'Narrateur', viewCv: 'Voir CV', downloadCv: 'Télécharger CV', startTour: 'Lancer Auto-Tour', stopTour: 'Pause Auto-Tour', stopBtn: 'Arrêter' },
        de: { narrateBtn: 'Erzählen', viewCv: 'CV ansehen', downloadCv: 'CV herunterladen', startTour: 'Auto-Tour starten', stopTour: 'Auto-Tour pausieren', stopBtn: 'Stopp' },
        ja: { narrateBtn: 'ナレーション', viewCv: 'CVを見る', downloadCv: 'CVダウンロード', startTour: '自動ツアー開始', stopTour: '自動ツアー停止', stopBtn: '停止' },
        ar: { narrateBtn: 'سرد', viewCv: 'عرض السيرة', downloadCv: 'تحميل السيرة', startTour: 'بدء الجولة التلقائية', stopTour: 'إيقاف الجولة', stopBtn: 'إيقاف' }
      };

      const RESUME_DATA = {
        lifecycleStages: [
          {
            code: '01 • DISCOVER',
            subtitle: 'Discovery, CXO Engagement & Business Blueprinting',
            description: 'I lead B2B lead generation, CXO & decision-maker engagement, product demonstrations, pre-sales ROI presentations, commercial proposals, negotiation, deal closure, requirement gathering, business blueprinting, GAP analysis, Fit-GAP workshops, and business process re-engineering aligned with global ERP standards.',
            narration: 'Stage 1, Discover. In my Discovery phase, I drive lead generation, CXO engagement, product demonstrations, pre-sales ROI presentations, commercial proposals, negotiation, and deal closure, followed by requirement gathering, business blueprinting, GAP analysis, Fit-GAP workshops, and business process re-engineering aligned with global ERP standards.',
            kpis: [
              { label: 'Commercial Scope', value: 'Full Sales Cycle & CXO Advisory' },
              { label: 'Discovery Output', value: 'Business Blueprint & Fit-GAP Sign-Off' },
              { label: 'Alignment', value: 'ROI Presentations & Global ERP Standards' }
            ],
            keywords: [
              'Lead Generation',
              'CXO Engagement',
              'Product Demonstrations',
              'Solution Consulting',
              'Negotiation & Deal Closure',
              'Requirement Gathering',
              'Business Blueprinting',
              'GAP Analysis',
              'Fit-GAP Workshops',
              'Business Process Re-engineering'
            ]
          },
          {
            code: '02 • DESIGN',
            subtitle: 'Solution Architecture, RBAC & SAP Process Equivalents',
            description: 'I architect functional configurations, role-based access control (RBAC), process automation, and ERP process equivalents for SAP PS (Project Planning, WBS Structure, Budgeting, Cost Control, Milestone Tracking), MM (Procurement, Vendor Management, Inventory Control, Material Planning, Warehouse Operations), SAP FI (General Ledger, AP/AR, Costing, Contractor Billing), and SAP SD (Sales Operations, CRM Workflows, Order Management, Client Billing).',
            narration: 'Stage 2, Design. I execute ERP functional configuration, solution design, Role-Based Access Control, and process automation across SAP PS, MM, FI, and SD equivalents—covering WBS structure, budgeting, cost control, procurement, inventory, general ledger, contractor billing, and sales order workflows.',
            kpis: [
              { label: 'Process Coverage', value: 'SAP PS / MM / FI / SD Equivalents' },
              { label: 'Security & Governance', value: 'Role-Based Access Control (RBAC)' },
              { label: 'Project Controls', value: 'WBS, Budgeting & Cost Control' }
            ],
            keywords: [
              'Functional Configuration',
              'Solution Design',
              'RBAC',
              'Process Automation',
              'SAP PS / MM / FI / SD Equivalents',
              'WBS Structure',
              'Budgeting',
              'Cost Control'
            ]
          },
          {
            code: '03 • BUILD',
            subtitle: 'Module Configuration, Custom Enhancements & JasperSoft MIS',
            description: 'I configure end-to-end modules across NWAY ERP, PPM, CRM, RMC Plants & Machinery, CHRM, Capital Accounts, and Weighbridge EXE software, while coordinating Java ERP interfaces, custom functional enhancements, and JasperSoft Studio MIS reports and dashboards.',
            narration: 'Stage 3, Build. I deliver module configuration across NWAY ERP, PPM, CRM, RMC Plants and Machinery, CHRM, Capital Accounts, and Weighbridge EXE software, while coordinating custom enhancements, Java integration interfaces, and JasperSoft Studio MIS reports and business analytics dashboards.',
            kpis: [
              { label: 'Core ERP Suite', value: 'NWAY ERP, PPM, CRM, CHRM, Weighbridge EXE' },
              { label: 'Analytics Engine', value: 'JasperSoft Studio MIS & Dashboards' },
              { label: 'Technical Integration', value: 'Java Interfaces & API Integration' }
            ],
            keywords: [
              'Module Configuration',
              'NWAY ERP',
              'PPM',
              'CRM',
              'RMC Plants & Machinery',
              'CHRM',
              'Capital Accounts',
              'Weighbridge EXE',
              'Custom Enhancements',
              'Java Integration Coordination',
              'JasperSoft Studio MIS & Dashboards'
            ]
          },
          {
            code: '04 • TEST',
            subtitle: 'Multi-Tier Testing, SQL Validation & Master Data Governance',
            description: 'I execute User Acceptance Testing (UAT), System Integration Testing (SIT), regression testing, and defect tracking alongside hands-on PostgreSQL and SQL queries for data extraction, data validation, and strict master data governance prior to production.',
            narration: 'Stage 4, Test. I lead UAT, SIT, regression testing, and defect tracking, backed by hands-on SQL queries, data extraction, data validation, and master data governance to verify clean data migration and production readiness.',
            kpis: [
              { label: 'Testing Rigor', value: 'UAT, SIT & Regression Cycles' },
              { label: 'Database Verification', value: 'SQL Queries, Extraction & Validation' },
              { label: 'Data Quality', value: 'Master Data Governance Sign-Off' }
            ],
            keywords: [
              'UAT',
              'SIT',
              'Regression Testing',
              'Defect Tracking',
              'SQL Queries',
              'Data Extraction',
              'Data Validation',
              'Master Data Governance'
            ]
          },
          {
            code: '05 • DEPLOY',
            subtitle: 'Cutover Planning, Upgradation & Multi-Sector Go-Live',
            description: 'I manage cutover planning, upgradation management, go-live readiness, and production rollouts across 7 core Indian industry verticals: Construction, EPC, Infrastructure, Manufacturing, Solar, Railway, and Real Estate.',
            narration: 'Stage 5, Deploy. I manage cutover planning, upgradation management, and go-live readiness across seven Indian industry verticals: Construction, EPC, Infrastructure, Manufacturing, Solar, Railway, and Real Estate.',
            kpis: [
              { label: 'Industry Verticals', value: '7 Core Indian Sectors Delivered' },
              { label: 'Launch Execution', value: 'Cutover Planning & Go-Live Readiness' },
              { label: 'System Evolution', value: 'Upgradation Management' }
            ],
            keywords: [
              'Cutover Planning',
              'Upgradation Management',
              'Go-Live Readiness',
              'Production Rollout',
              'Construction & EPC',
              'Infrastructure & Manufacturing',
              'Solar, Railway & Real Estate'
            ]
          },
          {
            code: '06 • SUPPORT',
            subtitle: 'Hypercare, End-User Training & Managed Service SLAs',
            description: 'I deliver post-go-live hypercare support, structured end-user training, Knowledge Transfer (KT) and Q&A sessions, client ticket management, staff augmentation deployment of 2+ consultants, and 4+ recurring Managed Service deals.',
            narration: 'Stage 6, Support. I provide hypercare support, end-user training, KT and Q&A sessions, and timely ticket resolution, while deploying 2 plus consultants through Staff Augmentation and managing 4 plus recurring Managed Service deals.',
            kpis: [
              { label: 'Staff Augmentation', value: '2+ Consultants Deployed' },
              { label: 'Managed Services', value: '4+ Recurring Deals Closed' },
              { label: 'User Adoption', value: 'Hypercare, KT & Q&A Enablement' }
            ],
            keywords: [
              'Hypercare Support',
              'End-User Training',
              'KT & Q&A Sessions',
              'Ticket Management',
              'SLA Resolution',
              'Staff Augmentation (2+)',
              'Managed Services (4+)'
            ]
          },
          {
            code: '07 • OPTIMIZE',
            subtitle: 'Continuous Optimization, SOP Governance & Revenue Growth',
            description: 'I drive continuous post-go-live process optimization, SOP documentation, KPI and ROI tracking, and analytics refinement—contributing to 3+ Crore in combined go-live and ERP training revenue (1 Crore at Strategic ERP India in 2025-2026 and 2 Crore at Nway ERP Technologies).',
            narration: 'Stage 7, Optimize. I drive continuous improvement, SOP documentation, KPI and ROI tracking, and dashboard analytics refinement—delivering over 3 Crore in combined go-live and ERP training revenue across Strategic ERP India and Nway ERP Technologies.',
            kpis: [
              { label: 'Combined Revenue', value: '₹3+ Crore Go-Live & Training' },
              { label: 'Process Governance', value: 'SOP Documentation & Re-engineering' },
              { label: 'Client Value', value: 'Recurring Revenue & Retention' }
            ],
            keywords: [
              'Continuous Improvement',
              'KPI & ROI Tracking',
              'SOP Documentation',
              'Process Re-engineering',
              'Analytics & Dashboard Refinement',
              'Recurring Revenue',
              'Client Retention'
            ]
          }
        ],
        kpiNarrations: [
          'KPI 1: I generated 1 Crore in revenue at Strategic ERP India in 2025 to 2026 through enterprise ERP software sales and implementation go-live.',
          'KPI 2: I delivered 2 Crore in go-live revenue at Nway ERP Technologies by driving new business acquisition and client relationships.',
          'KPI 3: I achieved a combined go-live revenue of over 3 Crore across ERP Training, consistently exceeding business growth objectives.',
          'KPI 4: With 4 plus years of ERP experience, I successfully deployed 2 plus consultants through Staff Augmentation and closed 4 plus Managed Service deals.'
        ],
        chapters: [
          {
            id: 'top',
            label: '01 • Hero & Identity',
            text: 'Hello, I am Vijay, an ERP Implementation Engineer with over 4 years of experience in ERP, SaaS, and Cloud ERP solutions, based in Chennai, India.'
          },
          {
            id: 'summary',
            label: '02 • Professional Summary',
            text: 'In my career across ERP, SaaS, and Cloud-based solutions, I have led implementation responsibilities across Lead Generation, CXO Engagement, Product Demonstrations, Solution Consulting, Negotiation, Deal Closure, User Training, Go-Live Support, Staff Augmentation with 2 plus consultants, and over 3 Crore in revenue across Construction, EPC, Infrastructure, Manufacturing, Solar, Railway, and Real Estate for India.'
          },
          {
            id: 'lifecycle',
            label: '03 • 7-Stage ERP Lifecycle',
            text: 'I execute the complete 7-stage ERP Delivery Lifecycle: Discover, Design, Build, Test, Deploy, Support, and Optimize—spanning Fit-GAP workshops, SAP PS, MM, FI, and SD equivalents, NWAY ERP modules, JasperSoft Studio MIS dashboards, SQL data validation, cutover planning, and hypercare support.'
          },
          {
            id: 'achievements',
            label: '04 • Key Achievements & KPIs',
            text: 'I generated 1 Crore in revenue at Strategic ERP India between 2025 and 2026, delivered 2 Crore in go-live revenue at Nway ERP Technologies, achieved over 3 Crore combined across ERP Training and go-lives, deployed 2 plus consultants through Staff Augmentation, and closed 4 plus Managed Service deals.'
          },
          {
            id: 'experience',
            label: '05 • Professional Experience',
            text: 'Since August 18, 2025, I have worked as an Implementation Engineer at IT Aakash Strategic ERP Private Limited in Mumbai, and from August 14, 2022 to August 14, 2025, I served as an ERP Junior Implementation Executive at NWAY Technologies Private Limited in Indore.'
          },
          {
            id: 'skills',
            label: '06 • Technical & Office 365 Skills',
            text: 'My technical skills include Java, Python, HTML, PostgreSQL, Jupyter Notebook, VS Code, Git, GitHub, API Integration, SAP S/4HANA, and ERP, alongside MS Word, Excel with VLOOKUP, HLOOKUP, XLOOKUP, Pivot Tables, IF Functions, and Data Cleaning, PowerPoint, Outlook, Microsoft Office 365, and fluency in English, Tamil, Telugu, and Hindi.'
          },
          {
            id: 'credentials',
            label: '07 • Certifications & Education',
            text: 'I hold a completed ERP Certification from NWAY Technologies Private Limited, a Bachelor of Engineering in Computer Science from Anna University Gojan School of Business and Technology for 2018 to 2022, and HSC and SSC qualifications from The Muthialpet Higher Secondary School.'
          }
        ]
      };

      // =========================================================================
      // 2. UI HELPERS & TOAST NOTIFICATIONS
      // =========================================================================
      function showToast(msg) {
        const banner = document.getElementById('toastBanner');
        const textEl = document.getElementById('toastMessage');
        if (!banner || !textEl) return;
        textEl.textContent = msg;
        banner.classList.add('is-visible');
        clearTimeout(appState.toastTimer);
        appState.toastTimer = setTimeout(() => {
          banner.classList.remove('is-visible');
        }, 3200);
      }

      function updateStatus(msg) {
        const el = document.getElementById('liveStatusText');
        if (el) el.textContent = msg;
      }

      function setCaption(tag, text) {
        const tagEl = document.getElementById('captionStatusTag');
        const txtEl = document.getElementById('captionText');
        if (tagEl) tagEl.textContent = tag;
        if (txtEl) txtEl.textContent = text;
      }

      // =========================================================================
      // 3. REAL-TIME CANVAS SPEECH OVERLAY & PRESENTER AURA
      // =========================================================================
      function initSpeechOverlayCanvas() {
        const canvas = document.getElementById('speechOverlayCanvas');
        if (!canvas || !canvas.getContext) return;
        const ctx = canvas.getContext('2d');
        let phase = 0;

        function renderLoop() {
          ctx.clearRect(0, 0, canvas.width, canvas.height);
          if (appState.speaking) {
            phase += 0.22;
            const pulse = 0.5 + 0.5 * Math.sin(phase);
            appState.mouthEnergy = pulse;

            ctx.save();
            ctx.strokeStyle = 'rgba(184, 51, 255, ' + (0.35 + 0.45 * pulse).toFixed(2) + ')';
            ctx.lineWidth = 2.5;
            ctx.beginPath();
            ctx.arc(canvas.width / 2, canvas.height / 2, 34 + pulse * 2.5, 0, Math.PI * 2);
            ctx.stroke();

            ctx.fillStyle = 'rgba(224, 170, 255, ' + (0.4 + 0.4 * pulse).toFixed(2) + ')';
            const barCount = 5;
            const totalW = barCount * 5;
            const startX = (canvas.width - totalW) / 2;
            for (let i = 0; i < barCount; i++) {
              const h = 3 + Math.abs(Math.sin(phase + i * 0.9)) * 7;
              ctx.fillRect(startX + i * 5, canvas.height - 8 - h, 3, h);
            }
            ctx.restore();
          }
          requestAnimationFrame(renderLoop);
        }
        requestAnimationFrame(renderLoop);
      }

      function setSpeakingVisuals(active, labelText) {
        appState.speaking = active;
        const ring = document.getElementById('presenterRing');
        const wave = document.getElementById('presenterWave');
        const dot = document.getElementById('presenterLiveDot');
        const chapLabel = document.getElementById('presenterChapterLabel');

        if (ring) {
          if (active) ring.classList.add('is-speaking-ring');
          else ring.classList.remove('is-speaking-ring');
        }
        if (wave) {
          if (active) wave.classList.remove('wave-idle');
          else wave.classList.add('wave-idle');
        }
        if (dot) {
          dot.style.background = active ? '#A100FF' : '#9CA3AF';
          dot.style.boxShadow = active ? '0 0 10px #A100FF' : 'none';
        }
        if (chapLabel && labelText) {
          chapLabel.textContent = labelText;
        }
      }

      // =========================================================================
      // 4. SPEECH SYNTHESIS ENGINE (WITH TIMED OFFLINE FALLBACK)
      // =========================================================================
      function cancelSpeechOnly() {
        clearTimeout(appState.fallbackTimer);
        appState.fallbackTimer = null;
        if ('speechSynthesis' in window) {
          try {
            window.speechSynthesis.cancel();
          } catch (e) {
            // Ignore cancel errors in restricted environments
          }
        }
        setSpeakingVisuals(false);
      }

      function stopAllAutomation() {
        appState.automationMode = 'none';
        cancelSpeechOnly();
        clearKpiHighlights();
        updateAutomationButtonsUI();
        setSpeakingVisuals(false, 'Ready for 1st-Person AI Narration');
        updateStatus('Automation stopped');
      }

      function speakUtterance(text, label, onComplete) {
        cancelSpeechOnly();
        setCaption(label || 'AI NARRATION', text);
        setSpeakingVisuals(true, label || 'Narrating...');

        const pace = parseFloat(document.getElementById('paceSelect')?.value || '1') || 1;
        const estimatedMs = Math.max(2600, Math.min(18000, Math.round((text.length * 58) / pace)));

        let finished = false;
        function finishStep() {
          if (finished) return;
          finished = true;
          clearTimeout(appState.fallbackTimer);
          appState.fallbackTimer = null;
          setSpeakingVisuals(false);
          if (typeof onComplete === 'function') {
            onComplete();
          }
        }

        appState.fallbackTimer = setTimeout(finishStep, estimatedMs + 600);

        if ('speechSynthesis' in window) {
          try {
            const utter = new SpeechSynthesisUtterance(text);
            utter.lang = SPEECH_LOCALES[appState.lang] || 'en-IN';
            utter.rate = pace;
            utter.pitch = 1;
            utter.onstart = function () {
              setSpeakingVisuals(true, label);
            };
            utter.onend = function () {
              setTimeout(finishStep, 320);
            };
            utter.onerror = function () {
              // Keep timed fallback active so captions & auto-advance continue cleanly
            };
            window.speechSynthesis.speak(utter);
          } catch (err) {
            // Timed fallback handles progression
          }
        }
      }

      function updateAutomationButtonsUI() {
        const dict = I18N[appState.lang] || I18N.en;
        const tourBtn = document.getElementById('autoTourToggleBtn');
        const tourIcon = document.getElementById('autoTourIcon');
        const tourText = document.getElementById('autoTourText');
        const lcIcon = document.getElementById('lifecycleAutoIcon');
        const lcText = document.getElementById('lifecycleAutoText');

        const isFull = appState.automationMode === 'fullTour';
        const isLc = appState.automationMode === 'lifecycle';

        if (tourBtn) {
          if (isFull) tourBtn.classList.add('is-active');
          else tourBtn.classList.remove('is-active');
        }
        if (tourIcon) tourIcon.textContent = isFull ? '⏸' : '▶';
        if (tourText) tourText.textContent = isFull ? dict.stopTour : dict.startTour;

        if (lcIcon) lcIcon.textContent = isLc ? '⏸' : '▶';
        if (lcText) lcText.textContent = isLc ? 'Stop 7-Stage Auto-Play' : dict.autoPlayStages;
      }

      // =========================================================================
      // 5. PROFILE PHOTO FRAMING ("Vijay Profile (1).png" PRIMARY)
      // =========================================================================
      function applyPhotoSource(imgEl) {
        if (!imgEl) return;
        imgEl.style.display = 'block';
        imgEl.dataset.fb1 = '';
        imgEl.dataset.fb2 = '';
        imgEl.dataset.fb3 = '';
        imgEl.dataset.fb4 = '';
        imgEl.src = 'Vijay Profile (1).png';
      }

      function setProfilePhotoMode(mode) {
        const isSuit = mode === 'suit';
        appState.photoMode = isSuit ? 'suit' : 'portrait';

        const portraitBtn = document.getElementById('viewPortraitBtn');
        const suitBtn = document.getElementById('viewStandingBtn');
        const presenterImg = document.getElementById('presenterPhotoImg');
        const fallbackSvg = document.getElementById('presenterFallbackSvg');
        const heroImg = document.getElementById('heroStandingPhotoImg');
        const heroFb = document.getElementById('heroProfileFallback');

        if (portraitBtn && suitBtn) {
          portraitBtn.className = !isSuit ? 'mode-btn active' : 'mode-btn inactive';
          suitBtn.className = isSuit ? 'mode-btn active' : 'mode-btn inactive';
        }

        if (fallbackSvg) fallbackSvg.style.display = 'none';
        if (heroFb) heroFb.style.display = 'none';

        if (presenterImg) {
          applyPhotoSource(presenterImg);
          presenterImg.style.objectPosition = isSuit ? '50% 22%' : '50% 18%';
        }

        if (heroImg) {
          applyPhotoSource(heroImg);
          heroImg.style.objectPosition = isSuit ? '50% 22%' : '50% 18%';
        }
      }

      // =========================================================================
      // 6. 7-STAGE ERP DELIVERY LIFECYCLE BUTTON-BY-BUTTON AUTOMATION
      // =========================================================================
      function renderLifecycleStage(idx, shouldScroll) {
        const stages = RESUME_DATA.lifecycleStages;
        const safeIdx = ((idx % stages.length) + stages.length) % stages.length;
        appState.currentStageIdx = safeIdx;
        const stage = stages[safeIdx];

        document.querySelectorAll('.lifecycle-tab').forEach((btn, i) => {
          if (i === safeIdx) btn.classList.add('is-active');
          else btn.classList.remove('is-active');
        });

        const codeEl = document.getElementById('lifecycleStageCode');
        const subEl = document.getElementById('lifecycleStageSubtitle');
        const descEl = document.getElementById('lifecycleStageDesc');
        const kpiWrap = document.getElementById('lifecycleStageKpis');
        const kwWrap = document.getElementById('lifecycleStageKeywords');

        if (codeEl) codeEl.textContent = stage.code;
        if (subEl) subEl.textContent = stage.subtitle;
        if (descEl) descEl.textContent = stage.description;

        if (kpiWrap) {
          kpiWrap.innerHTML = '';
          stage.kpis.forEach((kpi) => {
            const box = document.createElement('div');
            box.className = 'lifecycle-kpi-box';
            box.innerHTML = `<div class="lifecycle-kpi-label">${kpi.label}</div><div class="lifecycle-kpi-val">${kpi.value}</div>`;
            kpiWrap.appendChild(box);
          });
        }

        if (kwWrap) {
          kwWrap.innerHTML = '';
          stage.keywords.forEach((kw) => {
            const btn = document.createElement('button');
            btn.type = 'button';
            btn.className = 'kw-btn';
            btn.textContent = kw;
            btn.addEventListener('click', function () {
              stopAllAutomation();
              kwWrap.querySelectorAll('.kw-btn').forEach((b) => b.classList.remove('is-active'));
              btn.classList.add('is-active');
              const kwNarration = `In ${stage.code}, my work on ${kw} includes: ${stage.description}`;
              speakUtterance(kwNarration, `${stage.code} • ${kw}`);
            });
            kwWrap.appendChild(btn);
          });
        }

        if (shouldScroll) {
          document.getElementById('lifecycle')?.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
        }
      }

      function playLifecycleStep(idx) {
        if (appState.automationMode !== 'lifecycle') return;
        const stages = RESUME_DATA.lifecycleStages;
        if (idx >= stages.length) {
          stopAllAutomation();
          showToast('Completed all 7 ERP Delivery Lifecycle stages.');
          return;
        }
        renderLifecycleStage(idx, true);
        const stage = stages[idx];
        updateStatus(`Auto-Playing Lifecycle: ${stage.code}`);
        speakUtterance(stage.narration, stage.code, function () {
          if (appState.automationMode === 'lifecycle') {
            playLifecycleStep(idx + 1);
          }
        });
      }

      function startLifecycleAutoPlay() {
        stopAllAutomation();
        appState.automationMode = 'lifecycle';
        updateAutomationButtonsUI();
        showToast('Starting button-by-button automation across all 7 Lifecycle stages...');
        playLifecycleStep(0);
      }

      // =========================================================================
      // 7. CLICKABLE KPI CARDS & KPI AUTO-NARRATION
      // =========================================================================
      function clearKpiHighlights() {
        document.querySelectorAll('.kpi-card').forEach((card) => card.classList.remove('is-narrating'));
      }

      function narrateSingleKpi(idx, onComplete) {
        const cards = document.querySelectorAll('.kpi-card');
        clearKpiHighlights();
        const card = cards[idx];
        if (card) {
          card.classList.add('is-narrating');
        }
        const text = RESUME_DATA.kpiNarrations[idx] || '';
        speakUtterance(text, `KPI 0${idx + 1} / 04`, function () {
          if (card) card.classList.remove('is-narrating');
          if (typeof onComplete === 'function') onComplete();
        });
      }

      function playKpiStep(idx) {
        if (appState.automationMode !== 'kpis') return;
        if (idx >= RESUME_DATA.kpiNarrations.length) {
          stopAllAutomation();
          showToast('Completed all KPI achievement narrations.');
          return;
        }
        document.getElementById('achievements')?.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
        updateStatus(`Narrating KPI ${idx + 1} of 4`);
        narrateSingleKpi(idx, function () {
          if (appState.automationMode === 'kpis') {
            playKpiStep(idx + 1);
          }
        });
      }

      function startKpiAutoNarration() {
        stopAllAutomation();
        appState.automationMode = 'kpis';
        updateAutomationButtonsUI();
        showToast('Auto-narrating all 4 Key Achievement KPIs...');
        playKpiStep(0);
      }

      // =========================================================================
      // 8. FULL PORTFOLIO AUTO-TOUR (SECTIONS + LIFECYCLE STAGES + KPIs)
      // =========================================================================
      function buildFullTourQueue() {
        const queue = [];
        queue.push({
          sectionId: 'top',
          label: '01 • Hero & Identity',
          text: RESUME_DATA.chapters[0].text
        });
        queue.push({
          sectionId: 'summary',
          label: '02 • Professional Summary',
          text: RESUME_DATA.chapters[1].text
        });
        RESUME_DATA.lifecycleStages.forEach((st, idx) => {
          queue.push({
            sectionId: 'lifecycle',
            stageIdx: idx,
            label: st.code,
            text: st.narration
          });
        });
        RESUME_DATA.kpiNarrations.forEach((kpiText, idx) => {
          queue.push({
            sectionId: 'achievements',
            kpiIdx: idx,
            label: `Achievement KPI 0${idx + 1}`,
            text: kpiText
          });
        });
        queue.push({
          sectionId: 'experience',
          label: '05 • Professional Experience',
          text: RESUME_DATA.chapters[4].text
        });
        queue.push({
          sectionId: 'skills',
          label: '06 • Technical & Office 365 Skills',
          text: RESUME_DATA.chapters[5].text
        });
        queue.push({
          sectionId: 'credentials',
          label: '07 • Certifications & Education',
          text: RESUME_DATA.chapters[6].text
        });
        return queue;
      }

      function runFullTourStep(stepIdx) {
        if (appState.automationMode !== 'fullTour') return;
        const queue = buildFullTourQueue();
        if (stepIdx >= queue.length) {
          stopAllAutomation();
          showToast('Completed full portfolio AI walkthrough.');
          return;
        }
        const item = queue[stepIdx];
        clearKpiHighlights();

        const targetEl = document.getElementById(item.sectionId);
        if (targetEl) {
          targetEl.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }
        if (typeof item.stageIdx === 'number') {
          renderLifecycleStage(item.stageIdx, false);
        }
        if (typeof item.kpiIdx === 'number') {
          const card = document.querySelectorAll('.kpi-card')[item.kpiIdx];
          if (card) card.classList.add('is-narrating');
        }

        updateStatus(`Full Auto-Tour (${stepIdx + 1}/${queue.length}): ${item.label}`);
        speakUtterance(item.text, item.label, function () {
          if (appState.automationMode === 'fullTour') {
            runFullTourStep(stepIdx + 1);
          }
        });
      }

      function startFullAutoTour() {
        stopAllAutomation();
        appState.automationMode = 'fullTour';
        updateAutomationButtonsUI();
        showToast('Starting full portfolio AI auto-tour...');
        runFullTourStep(0);
      }

      function speakChapter(idx) {
        stopAllAutomation();
        const chapters = RESUME_DATA.chapters;
        const safeIdx = ((idx % chapters.length) + chapters.length) % chapters.length;
        appState.chapterIdx = safeIdx;
        const ch = chapters[safeIdx];
        document.getElementById(ch.id)?.scrollIntoView({ behavior: 'smooth', block: 'start' });
        speakUtterance(ch.text, ch.label);
      }

      // =========================================================================
      // 9. MULTI-LANGUAGE SWITCHER & VOICE COMMANDS
      // =========================================================================
      function applyLanguage(langCode) {
        const selected = I18N[langCode] ? langCode : 'en';
        appState.lang = selected;
        const selEl = document.getElementById('languageSelect');
        if (selEl) selEl.value = selected;

        const dict = I18N[selected] || I18N.en;
        document.querySelectorAll('[data-i18n]').forEach((el) => {
          const key = el.getAttribute('data-i18n');
          if (key && Object.prototype.hasOwnProperty.call(dict, key)) {
            el.textContent = dict[key];
          }
        });

        updateAutomationButtonsUI();
        showToast('Language set to ' + selected.toUpperCase());
      }

      function executeVoiceCommand(rawText) {
        const cmd = (rawText || '').toLowerCase().trim();
        if (!cmd) return;

        if (cmd.includes('start tour') || cmd.includes('full tour') || cmd.includes('auto tour')) {
          startFullAutoTour();
        } else if (cmd.includes('play lifecycle') || cmd.includes('lifecycle')) {
          startLifecycleAutoPlay();
        } else if (cmd.includes('discover')) {
          stopAllAutomation();
          renderLifecycleStage(0, true);
          speakUtterance(RESUME_DATA.lifecycleStages[0].narration, '01 • DISCOVER');
        } else if (cmd.includes('design')) {
          stopAllAutomation();
          renderLifecycleStage(1, true);
          speakUtterance(RESUME_DATA.lifecycleStages[1].narration, '02 • DESIGN');
        } else if (cmd.includes('build')) {
          stopAllAutomation();
          renderLifecycleStage(2, true);
          speakUtterance(RESUME_DATA.lifecycleStages[2].narration, '03 • BUILD');
        } else if (cmd.includes('test')) {
          stopAllAutomation();
          renderLifecycleStage(3, true);
          speakUtterance(RESUME_DATA.lifecycleStages[3].narration, '04 • TEST');
        } else if (cmd.includes('deploy')) {
          stopAllAutomation();
          renderLifecycleStage(4, true);
          speakUtterance(RESUME_DATA.lifecycleStages[4].narration, '05 • DEPLOY');
        } else if (cmd.includes('support')) {
          stopAllAutomation();
          renderLifecycleStage(5, true);
          speakUtterance(RESUME_DATA.lifecycleStages[5].narration, '06 • SUPPORT');
        } else if (cmd.includes('optimize')) {
          stopAllAutomation();
          renderLifecycleStage(6, true);
          speakUtterance(RESUME_DATA.lifecycleStages[6].narration, '07 • OPTIMIZE');
        } else if (cmd.includes('kpi') || cmd.includes('achievement')) {
          startKpiAutoNarration();
        } else if (cmd.includes('stop')) {
          stopAllAutomation();
          showToast('Stopped AI narration & automation.');
        } else if (cmd.includes('narrat') || cmd.includes('speak')) {
          speakChapter(appState.chapterIdx || 0);
        } else if (cmd.includes('experience') || cmd.includes('work')) {
          document.getElementById('experience')?.scrollIntoView({ behavior: 'smooth' });
          showToast('Jumped to Experience');
        } else if (cmd.includes('skill')) {
          document.getElementById('skills')?.scrollIntoView({ behavior: 'smooth' });
          showToast('Jumped to Skills');
        } else if (cmd.includes('education') || cmd.includes('certif')) {
          document.getElementById('credentials')?.scrollIntoView({ behavior: 'smooth' });
          showToast('Jumped to Education');
        } else if (cmd.includes('download') || cmd.includes('cv') || cmd.includes('resume')) {
          downloadCvFile();
        } else {
          showToast('Voice command: ' + cmd);
        }
      }

      function initVoiceRecognition() {
        const btn = document.getElementById('voiceListenBtn');
        const dot = document.getElementById('micStatusDot');
        const SpeechRec = window.SpeechRecognition || window.webkitSpeechRecognition;

        if (btn) {
          btn.addEventListener('click', function () {
            if (!SpeechRec) {
              showToast('SpeechRecognition unavailable; use the quick command buttons.');
              return;
            }
            if (appState.listening && appState.recognition) {
              appState.recognition.stop();
              appState.listening = false;
              if (dot) {
                dot.style.background = '#34D399';
                dot.style.animation = 'none';
              }
              return;
            }
            try {
              const rec = new SpeechRec();
              rec.lang = SPEECH_LOCALES[appState.lang] || 'en-IN';
              rec.interimResults = false;
              rec.maxAlternatives = 1;

              rec.onstart = function () {
                appState.listening = true;
                if (dot) {
                  dot.style.background = '#F43F5E';
                  dot.style.animation = 'micPing 1s cubic-bezier(0, 0, 0.2, 1) infinite';
                }
                showToast('Listening... speak a command.');
              };
              rec.onresult = function (ev) {
                const spoken = ev.results[0][0].transcript;
                executeVoiceCommand(spoken);
              };
              rec.onerror = function () {
                showToast('Mic permission unavailable; use the command chips.');
              };
              rec.onend = function () {
                appState.listening = false;
                if (dot) {
                  dot.style.background = '#34D399';
                  dot.style.animation = 'none';
                }
              };

              appState.recognition = rec;
              rec.start();
            } catch (e) {
              showToast('Could not start voice recognition.');
            }
          });
        }

        document.querySelectorAll('.voice-chip').forEach((chip) => {
          chip.addEventListener('click', function () {
            executeVoiceCommand(chip.getAttribute('data-voice') || '');
          });
        });
      }

      // =========================================================================
      // 10. CV MODAL, DOWNLOAD & OFFLINE HTML EXPORT
      // =========================================================================
      function openCvModal() {
        document.getElementById('cvModalBackdrop')?.classList.add('is-open');
      }

      function closeCvModal() {
        document.getElementById('cvModalBackdrop')?.classList.remove('is-open');
      }

      function downloadBlobFile(content, filename, mimeType) {
        try {
          const blob = new Blob([content], { type: mimeType });
          const url = URL.createObjectURL(blob);
          const link = document.createElement('a');
          link.href = url;
          link.download = filename;
          document.body.appendChild(link);
          link.click();
          document.body.removeChild(link);
          setTimeout(() => URL.revokeObjectURL(url), 1500);
          showToast('Downloaded ' + filename);
        } catch (err) {
          showToast('Download could not be initiated.');
        }
      }

      function downloadCvFile() {
        const bodyHtml = document.getElementById('cvDocumentBody')?.innerHTML || '';
        const cvDoc = `<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>VIJAY - CV</title>
  <style>
    body { font-family: Arial, Helvetica, sans-serif; color: #111; max-width: 860px; margin: 32px auto; padding: 0 20px; line-height: 1.55; }
    h1 { margin: 0; font-size: 28px; color: #0A0A0E; }
    h2 { font-size: 13px; text-transform: uppercase; letter-spacing: 1px; color: #7500C0; border-bottom: 1px solid #ddd; padding-bottom: 4px; margin-top: 20px; }
    ul { padding-left: 20px; }
  </style>
</head>
<body>${bodyHtml}</body>
</html>`;
        downloadBlobFile(cvDoc, 'Vijay_Resume_CV.html', 'text/html;charset=utf-8');
      }

      function saveOfflinePortfolioHtml() {
        stopAllAutomation();
        closeCvModal();
        const clone = document.documentElement.cloneNode(true);
        clone.querySelector('#toastBanner')?.classList.remove('is-visible');
        const fullHtml = '<!DOCTYPE html>\n' + clone.outerHTML;
        downloadBlobFile(fullHtml, 'index.html', 'text/html;charset=utf-8');
      }

      // =========================================================================
      // 11. SCROLL REVEALS, KPI COUNTERS & EVENT WIRING
      // =========================================================================
      function runCountersOnce() {
        document.querySelectorAll('.kpi-counter').forEach((el) => {
          const target = parseInt(el.getAttribute('data-target') || '0', 10);
          let val = 0;
          const step = Math.max(1, target / 20);
          const timer = setInterval(() => {
            val += step;
            if (val >= target) {
              el.textContent = String(target);
              clearInterval(timer);
            } else {
              el.textContent = String(Math.floor(val));
            }
          }, 40);
        });
      }

      function initScrollAnimations() {
        const sections = document.querySelectorAll('.reveal-section');
        if (!('IntersectionObserver' in window)) {
          sections.forEach((s) => s.classList.add('is-visible'));
          runCountersOnce();
          return;
        }

        let counted = false;
        const obs = new IntersectionObserver(
          (entries) => {
            entries.forEach((entry) => {
              if (entry.isIntersecting) {
                entry.target.classList.add('is-visible');
                if (!counted && entry.target.id === 'achievements') {
                  counted = true;
                  runCountersOnce();
                }
                obs.unobserve(entry.target);
              }
            });
          },
          { threshold: 0.12 }
        );

        sections.forEach((s) => obs.observe(s));
      }

      window.addEventListener('DOMContentLoaded', function () {
        initSpeechOverlayCanvas();
        initVoiceRecognition();
        initScrollAnimations();
        setProfilePhotoMode('portrait');
        renderLifecycleStage(0, false);

        document.getElementById('languageSelect')?.addEventListener('change', function (e) {
          applyLanguage(e.target.value);
        });

        document.getElementById('narrationBtn')?.addEventListener('click', function () {
          if (appState.speaking) stopAllAutomation();
          else speakChapter(appState.chapterIdx || 0);
        });
        document.getElementById('stopAllSpeechBtn')?.addEventListener('click', stopAllAutomation);
        document.getElementById('autoTourToggleBtn')?.addEventListener('click', function () {
          if (appState.automationMode === 'fullTour') stopAllAutomation();
          else startFullAutoTour();
        });
        document.getElementById('heroStartTourBtn')?.addEventListener('click', startFullAutoTour);

        document.getElementById('prevChapterBtn')?.addEventListener('click', function () {
          speakChapter(appState.chapterIdx - 1);
        });
        document.getElementById('nextChapterBtn')?.addEventListener('click', function () {
          speakChapter(appState.chapterIdx + 1);
        });

        document.querySelectorAll('.lifecycle-tab').forEach((btn) => {
          btn.addEventListener('click', function () {
            stopAllAutomation();
            const idx = parseInt(btn.getAttribute('data-stage') || '0', 10);
            renderLifecycleStage(idx, false);
            const stage = RESUME_DATA.lifecycleStages[idx];
            if (stage) {
              speakUtterance(stage.narration, stage.code);
            }
          });
        });

        document.getElementById('lifecycleAutoPlayBtn')?.addEventListener('click', function () {
          if (appState.automationMode === 'lifecycle') stopAllAutomation();
          else startLifecycleAutoPlay();
        });

        document.getElementById('lifecycleNarrateCurrentBtn')?.addEventListener('click', function () {
          stopAllAutomation();
          const stage = RESUME_DATA.lifecycleStages[appState.currentStageIdx || 0];
          if (stage) speakUtterance(stage.narration, stage.code);
        });

        document.getElementById('stagePrevBtn')?.addEventListener('click', function () {
          stopAllAutomation();
          const prevIdx = appState.currentStageIdx - 1;
          renderLifecycleStage(prevIdx, false);
          const stage = RESUME_DATA.lifecycleStages[appState.currentStageIdx];
          if (stage) speakUtterance(stage.narration, stage.code);
        });

        document.getElementById('stageNextBtn')?.addEventListener('click', function () {
          stopAllAutomation();
          const nextIdx = appState.currentStageIdx + 1;
          renderLifecycleStage(nextIdx, false);
          const stage = RESUME_DATA.lifecycleStages[appState.currentStageIdx];
          if (stage) speakUtterance(stage.narration, stage.code);
        });

        document.getElementById('autoNarrateKpisBtn')?.addEventListener('click', function () {
          if (appState.automationMode === 'kpis') stopAllAutomation();
          else startKpiAutoNarration();
        });

        document.querySelectorAll('.kpi-card').forEach((card) => {
          card.addEventListener('click', function () {
            stopAllAutomation();
            const idx = parseInt(card.getAttribute('data-kpi-idx') || '0', 10);
            narrateSingleKpi(idx);
          });
        });

        document.getElementById('narrateRole1Btn')?.addEventListener('click', function () {
          stopAllAutomation();
          speakUtterance(
            'Since August 18, 2025, I have worked as an Implementation Engineer at IT Aakash Strategic ERP Private Limited in Mumbai, delivering end-to-end ERP implementations across Construction, EPC, Infrastructure, Manufacturing, Solar, Railway, and Real Estate for India, including SAP PS, MM, FI, and SD equivalents, SQL data validation, JasperSoft Studio MIS dashboards, UAT and SIT testing, and hypercare support.',
            'Role 01 • IT Aakash Strategic ERP'
          );
        });

        document.getElementById('narrateRole2Btn')?.addEventListener('click', function () {
          stopAllAutomation();
          speakUtterance(
            'From August 14, 2022 to August 14, 2025, I served as an ERP Junior Implementation Executive at NWAY Technologies Private Limited in Indore, managing NWAY ERP, PPM, CRM, RMC Plants and Machinery, CHRM, Capital Accounts, and Weighbridge EXE software, engaging CXOs, closing 4 plus Managed Service deals, and delivering user training and ticket support.',
            'Role 02 • NWAY Technologies'
          );
        });

        document.getElementById('togglePresenterCompactBtn')?.addEventListener('click', function () {
          document.getElementById('presenterBody')?.classList.toggle('is-collapsed');
        });
        document.getElementById('viewPortraitBtn')?.addEventListener('click', function () {
          setProfilePhotoMode('portrait');
        });
        document.getElementById('viewStandingBtn')?.addEventListener('click', function () {
          setProfilePhotoMode('suit');
        });

        ['topViewCvBtn', 'heroViewBtn', 'footerViewBtn'].forEach((id) => {
          document.getElementById(id)?.addEventListener('click', openCvModal);
        });
        document.getElementById('closeCvModalBtn')?.addEventListener('click', closeCvModal);
        document.getElementById('cvModalBackdrop')?.addEventListener('click', function (e) {
          if (e.target === e.currentTarget) closeCvModal();
        });

        ['topDownloadCvBtn', 'heroDownloadBtn', 'footerDownloadBtn', 'modalDownloadCvBtn'].forEach((id) => {
          document.getElementById(id)?.addEventListener('click', downloadCvFile);
        });
        document.getElementById('modalPrintCvBtn')?.addEventListener('click', function () {
          window.print();
        });
        document.getElementById('saveOfflineHtmlBtn')?.addEventListener('click', saveOfflinePortfolioHtml);
      });
    })();
  </script>
