<template>
    <div class="page-wrapper">
        <main class="diagnostic-page">
            <Navbar />
            
            <Transition name="page-fade" mode="out-in">
                
                <section v-if="!showTunnel" key="hero" class="hero-section">
                    <div class="hero-container">
                        
                        <div class="hero-content">
                            <h1 class="main-title slide-up-delay">Besoin de<br><span class="hl">conseil</span>?</h1>
                            <p class="hero-subtitle slide-up-delay">
                                Contactez-nous dès maintenant <span class="free-accent">gratuitement</span>.
                            </p>

                            <div class="direct-numbers-block slide-up-delay-3">
                                <div class="number-item">
                                    <span class="number-country">Côte d'Ivoire</span>
                                    <a href="tel:+2250508884088" class="phone-number-link">
                                        <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" aria-hidden="true">
                                            <path stroke-linecap="round" stroke-linejoin="round" d="M2.25 6.75c0 8.284 6.716 15 15 15h2.25a2.25 2.25 0 0 0 2.25-2.25v-1.372c0-.516-.351-.966-.852-1.091l-4.423-1.106c-.44-.11-.902.055-1.173.417l-.97 1.293c-.282.376-.769.542-1.21.38a12.035 12.035 0 0 1-7.143-7.143c-.162-.441.004-.928.38-1.21l1.293-.97c.363-.271.527-.734.417-1.173L6.963 3.102a1.125 1.125 0 0 0-1.091-.852H4.5A2.25 2.25 0 0 0 2.25 4.5v2.25Z" />
                                        </svg>
                                        <span>+225 05 08 88 40 88</span>
                                    </a>
                                    <a href="https://wa.me/2250508884088" target="_blank" rel="noopener" class="whatsapp-text-link">
                                        Écrire sur WhatsApp →
                                    </a>
                                </div>

                                <div class="number-item">
                                    <span class="number-country">Bénin</span>
                                    <a href="tel:+2290157218391" class="phone-number-link">
                                        <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" aria-hidden="true">
                                            <path stroke-linecap="round" stroke-linejoin="round" d="M2.25 6.75c0 8.284 6.716 15 15 15h2.25a2.25 2.25 0 0 0 2.25-2.25v-1.372c0-.516-.351-.966-.852-1.091l-4.423-1.106c-.44-.11-.902.055-1.173.417l-.97 1.293c-.282.376-.769.542-1.21.38a12.035 12.035 0 0 1-7.143-7.143c-.162-.441.004-.928.38-1.21l1.293-.97c.363-.271.527-.734.417-1.173L6.963 3.102a1.125 1.125 0 0 0-1.091-.852H4.5A2.25 2.25 0 0 0 2.25 4.5v2.25Z" />
                                        </svg>
                                        <span>+229 01 57 21 83 91</span>
                                    </a>
                                    <a href="https://wa.me/2290157218391" target="_blank" rel="noopener" class="whatsapp-text-link">
                                        Écrire sur WhatsApp →
                                    </a>
                                </div>
                            </div>

                            <div class="specific-rdv-block slide-up-delay-3">
                                <p class="specific-prompt">Un problème spécifique ?</p>
                                <button type="button" class="discrete-rdv-btn" @click="startTunnel">
                                    <span>Prendre rendez-vous</span>
                                    <svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" aria-hidden="true">
                                        <path stroke-linecap="round" stroke-linejoin="round" d="M13.5 4.5 21 12m0 0-7.5 7.5M21 12H3" />
                                    </svg>
                                </button>
                            </div>
                        </div>

                        <!-- Right: Image with 4 Thought Bubbles -->
                        <div class="hero-image-wrapper slide-up">
                            <!-- Cercles concentriques qui s'étendent sur toute la section -->
                            <div class="photo-circles-ripple" aria-hidden="true">
                                <div class="circle circle-core"></div>
                                <div class="circle circle-1"></div>
                                <div class="circle circle-2"></div>
                                <div class="circle circle-3"></div>
                                <div class="circle circle-4"></div>
                                <div class="circle circle-5"></div>
                                <div class="circle circle-6"></div>
                            </div>

                            <img src="/PRINCIPALE2.png" alt="Diagnostic Juridique" class="hero-image" />
                        </div>
                    </div>

                    <!-- Queue de bulle de dialogue pour relier à la FAQ -->
                    <div class="hero-bubble-tail" aria-hidden="true">
                        <svg width="54" height="32" viewBox="0 0 54 32" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <path d="M0 0 C12 0 24 8 40 30 L42 32 C38 20 40 8 46 0 Z" fill="#0f0f0f"/>
                        </svg>
                    </div>
                </section>

                <!-- TUNNEL DE COMMUNICATION -->
                <DiagnosticTunnel v-else key="tunnel" @back="backToHero" />
            </Transition>

            <faqSection :faqsData="diagnosticFaqs" />
        </main>
    </div>
    <Footer />
</template>

<script lang="ts">
import { defineComponent, ref, watch } from 'vue';
import { useRoute, useRouter } from 'vue-router';
import Navbar from '../components/navigation/navbar.vue';
import Footer from '../components/sections/footerSection.vue';
import faqSection from '../components/sections/faqSection.vue'; 
import DiagnosticTunnel from '../components/sections/diagnosticTunnel.vue';

export default defineComponent({
    name: 'DiagnosticJuridiquePage',
    components: {
        Navbar,
        Footer,
        faqSection,
        DiagnosticTunnel
    },
    setup() {
        const diagnosticFaqs = ref([
            {
                question: "Sur quels sujets puis-je obtenir un diagnostic ?",
                answer: "Contrats, création d’entreprise, litiges, droit du travail, immobilier, fiscalité… Si vous hésitez, décrivez simplement votre situation.",
                isOpen: false
            },
            {
                question: "Le diagnostic est-il confidentiel ?",
                answer: "Oui, tous vos échanges avec nos juristes sont strictement confidentiels. Les informations que vous partagez ne sont utilisées que pour vous fournir une analyse appropriée.",
                isOpen: false
            },
            {
                question: "Quels sont les horaires de la ligne diagnostic ?",
                answer: "Notre ligne diagnostic est ouverte du lundi au vendredi, de 9h à 18h. Vous pouvez nous appeler directement pendant ces heures.",
                isOpen: false
            },
            {
                question: "Le diagnostic téléphonique remplace-t-il une consultation complète ?",
                answer: "Non. Il s’agit d’un premier état des lieux de votre situation. Le juriste vous indiquera si une consultation ou un accompagnement approfondi est utile.",
                isOpen: false
            },
            {
                question: "Que dois-je préparer avant mon appel ?",
                answer: "Il est conseillé de rassembler les documents clés liés à votre situation (contrat, correspondances, dates importantes, noms des parties). Cela permet un diagnostic plus précis en moins de temps.",
                isOpen: false
            }
        ]);

        const route = useRoute();
        const router = useRouter();
        const showTunnel = ref(route.query.rdv === '1');

        watch(() => route.query.rdv, (val) => {
            showTunnel.value = val === '1';
        });

        const startTunnel = () => {
            showTunnel.value = true;
            window.scrollTo({ top: 0, behavior: 'smooth' });
        };

        const backToHero = () => {
            showTunnel.value = false;
            if (route.query.rdv) {
                router.replace({ path: route.path });
            }
            window.scrollTo({ top: 0, behavior: 'smooth' });
        };

        return { 
            diagnosticFaqs, 
            showTunnel,
            startTunnel,
            backToHero
        };
    }
});
</script>

<style scoped>
/* ==========================================
   STYLE GLOBAL & MISE EN PAGE 
========================================== */
.page-wrapper {
    background-color: #f8fafc; 
    padding: 2rem 1rem;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    font-family: 'Inter', sans-serif;
    overflow-x: hidden;
}

.diagnostic-page {
    background-color: #ffffff; 
    width: 100%;
    max-width: 1200px;
    border-radius: 40px; 
    box-shadow: 0 25px 60px rgba(15, 23, 42, 0.04); 
    color: #0f172a; 
    overflow: hidden;
    display: flex;
    flex-direction: column;
    margin-bottom: 2rem; 
}

/* ==========================================
   FONDU HERO <-> TUNNEL
========================================== */
.page-fade-enter-active,
.page-fade-leave-active {
    transition: opacity 0.45s ease, transform 0.45s ease;
}
.page-fade-enter-from,
.page-fade-leave-to {
    opacity: 0;
    transform: translateY(12px);
}

/* ==========================================
   HERO SECTION (Motion Design)
========================================== */
.hero-section {
    width: 100%;
    padding: 7rem 2rem 5rem 2rem;
    position: relative;
    overflow: visible;
    z-index: 2;
    background: radial-gradient(circle at 72% 48%, #202b4a 20%, #141c30 45%, #0f0f0f 80%);
}

/* Queue de bulle de dialogue reliant à la FAQ */
.hero-bubble-tail {
    position: absolute;
    bottom: -31px;
    left: 90%;
    transform: translateX(-50%);
    z-index: 20;
    line-height: 0;
    pointer-events: none;
    filter: drop-shadow(0 6px 8px rgba(15, 23, 42, 0.08));
}

.hero-container {
    max-width: 1200px;
    margin: 0 auto;
    display: flex;
    align-items: center;
    gap: 4rem;
}

.hero-container p {
    color:aliceblue
}

.hero-image-wrapper {
    flex: 1;
    display: flex;
    justify-content: center;
    align-items: center;
    position: relative;
    width: 100%;
}

.hero-image {
    display: flex;
    width: 100%;
    max-width: 540px;
    min-width: 0;
    object-fit: contain;
    margin-bottom: 110px;
    position: relative;
    z-index: 2;
}

/* --- THOUGHT BUBBLES (4 around image) --- */
.thought-bubble {
    position: absolute;
    background: #ffffff;
    border: 2px solid rgba(226, 232, 240, 0.95);
    padding: 0.85rem 1.2rem;
    border-radius: 30px;
    box-shadow: 0 16px 36px rgba(0, 0, 0, 0.35), 0 0 20px rgba(255, 255, 255, 0.1);
    color: #0f2744;
    max-width: 195px;
    z-index: 10;
    text-align: center;
    transform: rotate(var(--rot, 0deg));
    transition: transform 0.35s cubic-bezier(0.16, 1, 0.3, 1), box-shadow 0.35s ease, border-color 0.3s ease;
    animation: floatBubble 6s ease-in-out infinite;
    cursor: default;
    user-select: none;
}

.thought-bubble:hover {
    transform: rotate(0deg) scale(1.05);
    box-shadow: 0 20px 42px rgba(0, 0, 0, 0.45), 0 0 25px rgba(56, 189, 248, 0.3);
    border-color: #38bdf8;
    z-index: 15;
}

.thought-bubble .bubble-text {
    color: #0f2744 !important;
    display: block;
    margin: 0;
    font-size: 0.88rem;
    font-weight: 700;
    line-height: 1.35;
}

/* Base tail circles (petits ronds de pensée) */
.thought-bubble::before,
.thought-bubble::after {
    content: '';
    position: absolute;
    background: #ffffff;
    border: 2px solid rgba(226, 232, 240, 0.95);
    border-radius: 50%;
    box-shadow: 0 6px 14px rgba(0, 0, 0, 0.25);
    transition: border-color 0.3s ease;
}

.thought-bubble:hover::before,
.thought-bubble:hover::after {
    border-color: #38bdf8;
}

@keyframes floatBubble {
    0%, 100% {
        transform: translateY(0) rotate(var(--rot, 0deg));
    }
    50% {
        transform: translateY(-8px) rotate(var(--rot, 0deg));
    }
}

/* --- QUESTION MARKS --- */
.q-mark {
    position: absolute;
    font-weight: 900;
    color: #b6b7b8;
    z-index: 5;
    user-select: none;
}

.q-1 {
    top: 5%;
    left: 20%;
    font-size: 5rem;
    opacity: 0.15;
    --rot: -15deg;
}
.q-2 {
    top: -5%;
    right: 30%;
    font-size: 3rem;
    opacity: 0.2;
    --rot: 20deg;
}

/* 1: Top Left (queue vers le bas à droite) */
.tb-1 {
    top: 30%;
    left: 10%;
    animation-delay: 0s;
}


/* 2: Top Right (queue vers le bas à gauche) */
.tb-2 {
    top: 30%;
    right: -2%;
    animation-delay: 1.5s;
}


/* 3: Middle/Bottom Left (queue vers le haut à droite) */
.tb-3 {
    top: 70%;
    left: 10%;
    animation-delay: 3s;
}

/* 4: Middle/Bottom Right (queue vers le haut à gauche) */
.tb-4 {
    top: 75%;
    right: 5%;
    animation-delay: 4.5s;
}

/* --- CERCLES CONCENTRIQUES QUI S'ÉTENDENT SUR TOUTE LA SECTION --- */
.photo-circles-ripple {
    position: absolute;
    top: calc(50% - 45px);
    left: 50%;
    width: 0;
    height: 0;
    pointer-events: none;
    z-index: 1;
}

.circle {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    border-radius: 50%;
    pointer-events: none;
    transition: all 0.4s ease;
}

/* 1. Cœur : premier cercle lumineux et clair sous la photo */
.circle-core {
    width: 440px;
    height: 440px;
    border: 1.5px solid rgba(49, 151, 245, 0.45);
    background: radial-gradient(circle at 40% 40%, rgba(56, 189, 248, 0.28) 0%, rgba(49, 151, 245, 0.16) 45%, rgba(15, 23, 42, 0) 75%);
    box-shadow: 0 0 50px 15px rgba(49, 151, 245, 0.25), inset 0 0 35px rgba(56, 189, 248, 0.15);
    animation: ripplePulse 7s ease-in-out infinite;
}

/* 2. Cercles concentriques s'étendant à travers la section */
.circle-1 {
    width: 640px;
    height: 640px;
    border: 1px solid rgba(49, 151, 245, 0.35);
    background: radial-gradient(circle, rgba(26, 98, 204, 0.12) 0%, rgba(15, 23, 42, 0) 70%);
    box-shadow: 0 0 40px rgba(49, 151, 245, 0.08);
    animation: ripplePulse 7s ease-in-out infinite;
}

.circle-2 {
    width: 880px;
    height: 880px;
    border: 1px solid rgba(49, 151, 245, 0.25);
    background: radial-gradient(circle, rgba(26, 98, 204, 0.08) 0%, rgba(15, 23, 42, 0) 70%);
    animation: ripplePulse 7s ease-in-out infinite 0.8s;
}

.circle-3 {
    width: 1160px;
    height: 1160px;
    border: 1px solid rgba(49, 151, 245, 0.2);
    background: radial-gradient(circle, rgba(26, 98, 204, 0.05) 0%, rgba(15, 23, 42, 0) 75%);
    animation: ripplePulse 7s ease-in-out infinite 1.6s;
}

.circle-4 {
    width: 1480px;
    height: 1480px;
    border: 1px dashed rgba(49, 151, 245, 0.16);
    background: radial-gradient(circle, rgba(26, 98, 204, 0.03) 0%, transparent 75%);
    animation: ripplePulse 7s ease-in-out infinite 2.4s;
}

.circle-5 {
    width: 1840px;
    height: 1840px;
    border: 1px solid rgba(49, 151, 245, 0.1);
    animation: ripplePulse 7s ease-in-out infinite 3.2s;
}

.circle-6 {
    width: 2240px;
    height: 2240px;
    border: 1px solid rgba(49, 151, 245, 0.06);
    animation: ripplePulse 7s ease-in-out infinite 4s;
}

@keyframes ripplePulse {
    0%, 100% {
        transform: translate(-50%, -50%) scale(1);
        opacity: 1;
    }
    50% {
        transform: translate(-50%, -50%) scale(1.02);
        opacity: 0.85;
    }
}

.hero-content {
    flex: 1.2;
    position: relative;
    z-index: 3;
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    text-align: left;
    gap: 1rem;
}

.lab {
    background-color: #f1f5f9;
    color: #10507e;
    padding: 0.5rem 1.2rem;
    border-radius: 50px;
    font-size: 0.85rem;
    font-weight: 700;
    letter-spacing: 0.5px;
    text-transform: uppercase;
    box-shadow: 0 2px 10px rgba(16, 80, 126, 0.05);
}

.main-title {
    font-size: clamp(4rem, 6vw, 4.7rem);
    font-weight: 800;
    line-height: 1.1;
    margin: 0;
    margin-top: 70px;
    color: #ffffff;
    letter-spacing: -1px;
}
.hl {
    color: #007fda;
    font-size: 4.7rem;
}

.hero-description {
    font-size: 1.2rem;
    line-height: 1.7;
    max-width: 650px;
    color: #475569;
}

/* --- ANIMATIONS HERO --- */
.slide-up {
    animation: slideUpFade 1s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    opacity: 0;
    transform: translateY(30px);
}
.slide-up-delay {
    animation: slideUpFade 1s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    animation-delay: 0.2s;
    opacity: 0;
    transform: translateY(30px);
}

.slide-up-delay-3 {
    animation: slideUpFade 1s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    animation-delay: 0.6s;
    opacity: 0;
    transform: translateY(30px);
}
@keyframes slideUpFade {
    to { opacity: 1; transform: translateY(0); }
}

.hero-svg {
    width: 32px; height: 32px;
}

@keyframes pulse {
    0% { transform: scale(0.8); opacity: 1; }
    100% { transform: scale(2.2); opacity: 0; }
}

/* --- SOUS-TITRE, NUMÉROS DIRECTS & RENDEZ-VOUS DISCRET --- */
.hero-subtitle {
    font-size: 1.1rem;
    line-height: 1.6;
    color: #dbeafe !important;
    margin: 0;
}

.free-accent {
    color: #ffffff;
    font-weight: 700;
    border-bottom: 2px solid #007fda;
    padding-bottom: 1px;
}

.direct-numbers-block {
    display: grid;
    grid-template-columns: repeat(2, minmax(max-content, 1fr));
    gap: 0.9rem;
    width: 100%;
    max-width: 580px;
    margin-top: 0.75rem;
}

.number-item {
    display: flex;
    flex-direction: column;
    gap: 0.35rem;
    padding: 0.95rem 1.05rem;
    min-width: 0;
    border-radius: 12px;
    background: rgba(255, 255, 255, 0.04);
    border: 1px solid rgba(56, 189, 248, 0.25);
    transition: border-color 0.25s ease, background-color 0.25s ease;
}

.number-item:hover {
    border-color: rgba(56, 189, 248, 0.55);
    background: rgba(255, 255, 255, 0.07);
}

.number-country {
    font-size: 0.72rem;
    font-weight: 700;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: #38bdf8;
}

.phone-number-link {
    display: inline-flex;
    align-items: center;
    gap: 0.45rem;
    color: #ffffff;
    text-decoration: none;
    font-size: clamp(0.92rem, 1.15vw, 1.08rem);
    font-weight: 700;
    letter-spacing: 0.01em;
    white-space: nowrap;
    transition: color 0.2s ease;
}

.phone-number-link svg {
    flex-shrink: 0;
    width: 16px;
    height: 16px;
}

.phone-number-link:hover {
    color: #38bdf8;
}

.phone-number-link:focus-visible,
.whatsapp-text-link:focus-visible,
.discrete-rdv-btn:focus-visible {
    outline: 2px solid #38bdf8;
    outline-offset: 2px;
}

.whatsapp-text-link {
    font-size: 0.82rem;
    font-weight: 500;
    color: #94a3b8;
    text-decoration: none;
    width: fit-content;
    margin-top: 0.1rem;
    transition: color 0.2s ease;
}

.whatsapp-text-link:hover {
    color: #4ade80;
}

.specific-rdv-block {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 0.85rem;
    margin-top: 1.25rem;
    padding-top: 1.25rem;
    border-top: 1px solid rgba(255, 255, 255, 0.12);
    width: 100%;
    max-width: 560px;
}

.specific-prompt {
    margin: 0;
    font-size: 0.92rem;
    color: #94a3b8 !important;
    font-weight: 400;
}

.discrete-rdv-btn {
    display: inline-flex;
    align-items: center;
    gap: 0.45rem;
    padding: 0.5rem 0.95rem;
    border-radius: 8px;
    background: transparent;
    border: 1px solid rgba(255, 255, 255, 0.22);
    color: #e2e8f0;
    font-size: 0.88rem;
    font-weight: 500;
    font-family: inherit;
    cursor: pointer;
    transition: border-color 0.25s ease, color 0.25s ease, background-color 0.25s ease;
}

.discrete-rdv-btn svg {
    transition: transform 0.2s ease;
}

.discrete-rdv-btn:hover {
    border-color: #38bdf8;
    color: #38bdf8;
    background: rgba(56, 189, 248, 0.08);
}

.discrete-rdv-btn:hover svg {
    transform: translateX(3px);
}

/* ==========================================
   RESPONSIVE
========================================== */

@media (max-width: 1050px) {
    .page-wrapper { padding: 0; background: #ffffff; }
    .diagnostic-page { border-radius: 0; box-shadow: none; margin-bottom: 0; }
    
    .hero-section {
        padding: 5rem 1.5rem 3rem;
        background: radial-gradient(circle at 50% 30%, #202b4a 20%, #141c30 45%, #0f0f0f 80%);
    }
    
    .hero-container {
        flex-direction: column-reverse;
        text-align: center;
        gap: 2.5rem;
    }
    
    /* Bulles adaptées sur tablette/mobile */
    .thought-bubble {
        max-width: 160px;
        font-size: 0.8rem;
        padding: 0.65rem 0.95rem;
    }
    
    .thought-bubble .bubble-text {
        font-size: 0.8rem;
    }
    
    .tb-1 {
        left: 0%;
        top: -4%;
    }
    .tb-2 {
        right: 0%;
        top: 2%;
    }
    .tb-3 {
        left: 0%;
        top: 56%;
    }
    .tb-4 {
        right: 0%;
        top: 66%;
    }
    
    .hero-content {
        align-items: center;
        text-align: center;
    }

    .direct-numbers-block {
        text-align: left;
    }

    .specific-rdv-block {
        justify-content: center;
    }

    .hero-image {
        margin-bottom: 0;
        margin-right: 20px;
        min-width: 400px;
    }

    .photo-circles-ripple {
        top: 50%;
        left: calc(50% - 10px);
    }

    .circle-core { width: 320px; height: 320px; }
    .circle-1 { width: 460px; height: 460px; }
    .circle-2 { width: 640px; height: 640px; }
    .circle-3 { width: 860px; height: 860px; }
    .circle-4 { width: 1120px; height: 1120px; }
    .circle-5 { width: 1420px; height: 1420px; }
    .circle-6 { width: 1760px; height: 1760px; }
}

@media (max-width: 768px) {
    .main-title {
        font-size: clamp(2.4rem, 10vw, 3.4rem);
        margin-top: 1.5rem;
    }

    .hl {
        font-size: inherit;
    }

    .direct-numbers-block {
        grid-template-columns: 1fr;
        max-width: 360px;
    }

    .specific-rdv-block {
        justify-content: center;
        max-width: 360px;
    }

    .hero-image {
        top: 0;
        margin-right: 0;
        min-width: 0;
        width: 100%;
        max-width: 340px;
    }
}

@media (max-width: 500px) {
    .circle-core { width: 250px; height: 250px; }
    .circle-1 { width: 350px; height: 350px; }
    .circle-2 { width: 480px; height: 480px; }
    .circle-3 { width: 640px; height: 640px; }
    .circle-4 { width: 820px; height: 820px; }
    .circle-5 { width: 1040px; height: 1040px; }
    .circle-6 { width: 1300px; height: 1300px; }
}
</style>