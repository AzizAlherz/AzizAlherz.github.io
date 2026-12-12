---
permalink: /
title: # "Abdulaziz (Aziz) Alherz"
layout: home
description: "Aziz Alherz is an Assistant Professor at Kuwait University using DFT, molecular dynamics, microkinetic modeling, and machine learning to design catalysts and materials for CO2 reduction, energy storage, and clean energy."
redirect_from: 
  - /about/
  - /about.html
---

{% include base_path %}

<section class="hero">
  <div class="container hero__inner">
    <div>
      <p class="eyebrow">Department of Chemical Engineering · Kuwait University</p>
      <h1 class="hero__title">Alherz Lab</h1>
      <p class="hero__lead">We use DFT, molecular dynamics, microkinetic modeling, and machine learning to design catalysts and materials for CO₂ reduction, energy storage, and clean energy.</p>
      <p class="hero__who">Aziz Alherz, Assistant Professor</p>
      <div class="hero__actions">
        <a class="button button--primary" href="{{ base_path }}/publications/">Publications</a>
        <a class="button button--secondary" href="#join">Join the lab</a>
      </div>
      {% include profile-icons.html %}
    </div>
    <img class="hero__portrait" src="{{ base_path }}/images/PersonalImage.webp" alt="Portrait of Aziz Alherz" width="400" height="414">
  </div>
</section>

<section class="section">
  <div class="container">
    <h2 class="section__title">Research Areas</h2>
    <p class="section__intro">Our research is focused on designing functional materials for a variety of applications in sustainability and clean energy:</p>
    <ul class="areas">
      <li class="area">
        <h3>Homogeneous Catalysis</h3>
        <p>Designing molecular catalysts and understanding reaction mechanisms for crucial chemical transformations, including CO₂ reduction (CO₂R), hydrogen evolution (HER), and oxygen reduction (ORR).</p>
      </li>
      <li class="area">
        <h3>Heterogeneous Catalysis</h3>
        <p>Discovering and optimizing solid-state catalysts and surfaces for the same key reactions (CO₂R, HER, ORR), with an emphasis on stability and efficiency.</p>
      </li>
      <li class="area">
        <h3>Energy Storage &amp; Conversion</h3>
        <p>Computationally screening and designing novel materials for advanced battery technologies, including their ionic transport and charge-discharge behavior, as well as materials for hydrogen (H₂) storage.</p>
      </li>
      <li class="area">
        <h3>Carbon Capture</h3>
        <p>Engineering advanced materials and processes for the selective and low-energy capture of CO₂ from industrial sources and the atmosphere.</p>
      </li>
    </ul>
    <figure class="figure figure--bare">
      <img src="{{ base_path }}/images/ResearchAreas.webp" alt="Three examples of the lab's work: dihydropyridines as organic electrocatalysts for CO₂ conversion to methanol, quinone derivatives as electrochemical CO₂ sorbents, and metal phosphide and metal/nitrogen-doped graphene electrocatalysts for CO₂ reduction." width="1540" height="477" loading="lazy">
    </figure>
  </div>
</section>

<section class="section">
  <div class="container">
    <h2 class="section__title">Engineering a Sustainable Energy Future</h2>
    <div class="split">
      <div class="prose">
        <p>Our research program is dedicated to confronting one of the 21st century's most pressing challenges: the transition from a fossil fuel-based economy to a sustainable and secure energy future. We believe this transition requires a two-pronged approach.</p>
        <p>First, we must address our existing carbon footprint by developing a <strong>circular carbon economy</strong>. Our goal is to shift the paradigm from treating CO₂ as a waste product to utilizing it as a valuable C1 feedstock. We develop technologies to capture carbon dioxide and catalytically convert it back into fuels and chemicals, effectively closing the carbon loop.</p>
        <p>Second, the successful integration of intermittent renewable sources like solar and wind hinges on our ability to store energy efficiently and affordably. To ensure a stable and reliable grid, we need robust <strong>energy storage</strong> solutions. Our work in this area focuses on next-generation battery materials: we model ionic transport and the charge-discharge process to guide their design.</p>
        <p>The Alherz Lab tackles both fronts of this grand challenge. We use advanced computational modeling to design the fundamental materials required for a resilient and fully decarbonized energy system.</p>
      </div>
      <figure class="figure">
        <img src="{{ base_path }}/images/MNCs-TOC.webp" alt="Share of metal–nitrogen sites (MN₁ to MN₄) formed in graphene from a metal cluster at 1200 K and at 600 K, with the trends in capacitance and potential of zero charge." width="1540" height="861" loading="lazy">
      </figure>
    </div>
  </div>
</section>

<section class="section">
  <div class="container">
    <h2 class="section__title">Computation-Driven Discovery</h2>
    <p class="section__intro">We operate at the interface of quantum chemistry, materials science, and data science to accelerate the discovery of next-generation materials for energy applications. Our methodology is built on a multi-scale modeling framework:</p>
    <dl class="deflist">
      <div>
        <dt>Density Functional Theory</dt>
        <dd>We use Density Functional Theory (DFT) to build an atomic-level understanding of surface chemistry, ionic transport, reaction pathways, and material properties.</dd>
      </div>
      <div>
        <dt>Molecular Dynamics</dt>
        <dd>Molecular dynamics (MD) simulations then follow these systems in motion at finite temperature, capturing how ions and molecules move through materials and across surfaces, behavior that static calculations miss.</dd>
      </div>
      <div>
        <dt>Microkinetic Models</dt>
        <dd>These atomic-scale insights are integrated into microkinetic models to simulate real-world performance and identify bottlenecks, whether in a catalytic cycle or a battery's charge-discharge process.</dd>
      </div>
      <div>
        <dt>Machine Learning</dt>
        <dd>We also leverage machine learning and neural networks to rapidly screen vast chemical spaces and predict key material properties, drastically reducing the time required for discovery.</dd>
      </div>
    </dl>
    <p class="section__intro">This integrated computational toolkit allows us to tackle complex problems across the energy landscape, from designing selective molecular catalysts to engineering high-capacity energy storage materials, and to rationally design them from first principles.</p>
    <div class="logo-row">
      <span class="logo-chip"><img src="{{ base_path }}/images/G16.jpg" alt="Gaussian 16" width="400" height="400" loading="lazy"></span>
      <span class="logo-chip"><img src="{{ base_path }}/images/jdftx.png" alt="JDFTx" width="256" height="256" loading="lazy"></span>
      <span class="logo-chip"><img src="{{ base_path }}/images/ORCA.svg" alt="ORCA" width="544" height="346" loading="lazy"></span>
      <span class="logo-chip"><img src="{{ base_path }}/images/QE.jpg" alt="Quantum ESPRESSO" width="1640" height="437" loading="lazy"></span>
    </div>
  </div>
</section>

<section class="section">
  <div class="container">
    <h2 class="section__title">Recent Publications</h2>
    <ul class="pub-list pub-list--first">
      {% assign recent = site.publications | sort: "date" | reverse %}
      {% for post in recent limit: 3 %}
        {% include publication-entry.html summary=false %}
      {% endfor %}
    </ul>
    <p class="section__more"><a href="{{ base_path }}/publications/">All publications</a></p>
  </div>
</section>

<section class="section">
  <div class="container">
    <div class="split">
      <div>
        <h2 class="section__title">Collaborations</h2>
        <p>Our research is highly collaborative and enriched by strong international partnerships with leading experimental and computational groups around the world:</p>
        <ul class="plain-list">
          <li><a href="https://lucascience.com/">Dr. Oana Luca</a>, University of Colorado Boulder</li>
          <li><a href="https://www.bradyworrell.com/">Dr. Brady Worrell</a>, University of Denver</li>
          <li><a href="https://chem.rutgers.edu/research/faculty-research/139-dismukes-charles">Dr. Charles G. Dismukes</a>, Rutgers University</li>
          <li><a href="https://scholar.google.com/citations?user=a6OeEnYAAAAJ&amp;hl=en">Dr. Mahak Dhiman</a>, CSIR-Indian Institute of Petroleum</li>
          <li><a href="https://www.uhasselt.be/en/onderzoeksgroepen-en/iumat-ee/people/prof-dr-momo-safari">Prof. Momo Safari</a>, Hasselt University | IUMAT</li>
        </ul>
      </div>
      <div>
        <h2 class="section__title">Education</h2>
        <p>Dr. Alherz received his B.S., M.S., and Ph.D. in Chemical Engineering from the <strong>University of Colorado Boulder</strong>, under the supervision of <strong>Prof. Charles B. Musgrave</strong>.</p>
        <div class="logo-row">
          <a class="logo-chip logo-chip--tall" href="https://engineering.ku.edu.kw/che"><img src="{{ base_path }}/images/KULogo.png" alt="Kuwait University, Department of Chemical Engineering" width="432" height="720" loading="lazy"></a>
          <a class="logo-chip logo-chip--wide" href="https://www.colorado.edu/lab/musgrave-research-group/"><img src="{{ base_path }}/images/CUBoulder-CEAS-Below.png" alt="University of Colorado Boulder: Musgrave Research Group" width="2052" height="290" loading="lazy"></a>
        </div>
      </div>
    </div>
  </div>
</section>

<section class="section" id="join">
  <div class="container">
    <h2 class="section__title">Join Our Team!</h2>
    <div class="prose">
      <p><strong>We are actively seeking motivated M.S. and Ph.D. students and Research Assistants to join our group!</strong></p>
      <p>If you are passionate about using computational chemistry and data science to solve real-world energy and environmental problems, please connect with me. Email me to discuss research projects and academic advising/mentorship opportunities.</p>
      <p><a class="button button--primary" href="mailto:{{ site.author.email }}">Email Dr. Alherz</a></p>
    </div>
  </div>
</section>
