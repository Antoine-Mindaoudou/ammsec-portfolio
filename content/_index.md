---
# Leave the homepage title empty to use the site title
title: ''
summary: ''
date: 2025-01-05
type: landing

design:
  # Default section spacing
  spacing: '0'

sections:
  # Developer Hero - Gradient background with name, role, social, and CTAs
  - block: dev-hero
    id: hero
    content:
      username: me
      greeting: "Hi, I'm"
      show_status: true
      show_scroll_indicator: true
      typewriter:
        enable: true
        prefix: "Specialising in"
        strings:
          - "Information Rights & Data Protection"
          - "Regulatory Policy & Governance"
          - "Risk Assessment & ISO 27001"
          - "Strategic Research & Analysis"
        type_speed: 70
        delete_speed: 40
        pause_time: 2500
      cta_buttons:
        - text: View My Work
          url: "#projects"
          icon: arrow-down
        - text: Get In Touch
          url: "#contact"
          icon: envelope
    design:
      style: centered
      avatar_shape: circle
      animations: true
      background:
        color:
          light: "#fafafa"
          dark: "#0a0a0f"
      spacing:
        padding: ["6rem", "0", "4rem", "0"]

  # Filterable Portfolio - Alpine.js powered project filtering
  - block: portfolio
    id: projects
    content:
      title: "Featured Projects"
      subtitle: "A selection of my recent security and risk projects"
      count: 6
      filters:
        folders:
          - projects
      buttons:
        - name: All
          tag: '*'
        - name: GRC & Risk Management
          tag: GRC
        - name: eDiscovery
          tag: eDiscovery
        - name: Cloud
          tag: Cloud
        - name: Digital Forensics
          tag: Forensics
      default_button_index: 0
      # Archive link auto-shown if more projects exist than 'count' above
      # archive:
      #   enable: false  # Set to false to explicitly hide
      #   text: "Browse All"  # Customize text
      #   link: "/work/"  # Custom URL
    design:
      columns: 3
      background:
        color:
          light: "#ffffff"
          dark: "#0d0d12"
      spacing:
        padding: ["4rem", "0", "4rem", "0"]

  # Visual Security Stack - Icons organised by category
  - block: tech-stack
    id: skills
    content:
      title: "Expertise & Regulatory Tools"
      subtitle: "Bridging the gap between technical security and information rights"
      categories:
        - name: Governance & Regulation
          items:
            - name: Risk Management & GRC
              icon: custom/risk
            - name: Data Protection & DLP
              icon: custom/data
            - name: Identity & Access Management (IAM)
              icon: custom/identity
            - name: Cloud Security Fundamentals (Azure)
              icon: devicon/azure

        - name: eDiscovery & Legal Technology
          items:
            - name: Relativity
              icon: custom/relativity
            - name: Microsoft Purview eDiscovery
              icon: custom/purview
            - name: Legal Hold & Retention
              icon: custom/legal
            - name: Evidence Handling & Documentation
              icon: custom/document

        - name: Blue Team & Incident Response
          items:
            - name: Windows Security & Event Analysis
              icon: devicon/windows11
            - name: Linux Security
              icon: devicon/linux
            - name: Network Traffic Analysis (Wireshark)
              icon: custom/wireshark
            - name: Incident Response
              icon: custom/incident

        - name: Programming & Automation
          items:
            - name: Python (Security Scripting)
              icon: devicon/python
            - name: SQL / MySQL
              icon: devicon/mysql
            - name: PowerShell Automation
              icon: devicon/powershell
            - name: Git & GitHub
              icon: brands/github
            - name: C# Development
              icon: devicon/csharp

        - name: Testing & Lab Environments
          items:
            - name: Network Reconnaissance (Nmap)
              icon: custom/nmap
            - name: Web Application Testing (Burp Suite)
              icon: custom/burpsuite
            - name: Kali Linux (Lab Environment)
              icon: custom/kali

    design:
      style: grid
      columns: 4
      show_levels: false
      background:
        color:
          light: "#f5f5f5"
          dark: "#08080c"
      spacing:
        padding: ["4rem", "0", "4rem", "0"]

  # Certifications Section (Single Line)
  - block: tech-stack
    id: certifications
    content:
      title: "Certifications"
      subtitle: "Industry-recognised credentials"
      categories:
        - name: Certifications
          items:
            - name: "Security+"
              icon: custom/comptia
            - name: "Blue Team Level 1 (BTL1)"
              icon: custom/shield
            - name: "Microsoft SC-900"
              icon: devicon/azure
            - name: "Purview (Retention & eDiscovery)"
              icon: custom/purview
            - name: "Relativity Certified Pro"
              icon: custom/relativity
            - name: "Google Cybersecurity Specialization"
              icon: devicon/google

    design:
      style: grid
      show_levels: false
      background:
        color:
          light: "#ffffff"
          dark: "#0d0d12"
      spacing:
        padding: ["4rem", "0", "4rem", "0"]

  # Experience Timeline - pulls from the author profile (content/authors/me)
  - block: resume-experience
    id: experience
    content:
      title: Experience
      date_format: Jan 2006
    design:
      columns: '1'
      background:
        color:
          light: "#f5f5f5"
          dark: "#08080c"
      spacing:
        padding: ["4rem", "0", "4rem", "0"]

  - block: collection
    id: writeups
    content:
      title: Recent Posts
      subtitle: 'Writeups of my recent labs, experiences and more'
      text: ''
      filters:
        folders:
          - writeups
        exclude_featured: false
      count: 6
      order: desc
    design:
      view: card
      columns: 3
      background:
        color:
          light: "#f5f5f5"
          dark: "#08080c"
      spacing:
        padding: ["4rem", "0", "4rem", "0"]

  # Contact Section
  - block: contact-info
    id: contact
    content:
      title: Get In Touch
      subtitle:
      text: |-
          I am currently seeking roles in governance, risk and compliance, data protection and eDiscovery. Whether you are looking to hire, collaborate, or just want to say hi, feel free to reach out.
      email: antoinemindaoudou@gmail.com
      autolink: true
    design:
      columns: '1'
      background:
        color:
          light: "#ffffff"
          dark: "#0d0d12"
      spacing:
        padding: ["4rem", "0", "4rem", "0"]

  # CTA Card
  - block: cta-card
    content:
      title: "Open to Opportunities"
      text: |-
        I'm currently seeking **graduate and early-career roles** in **governance, risk and compliance, data protection and eDiscovery**, and I'm open to security operations.
    design:
      card:
        # Light mode: soft pastel theme gradient | Dark mode: rich deep gradient
        css_class: 'bg-gradient-to-br from-primary-200 via-primary-100 to-secondary-200 dark:from-primary-600 dark:via-primary-700 dark:to-secondary-700'
        text_color: dark
      background:
        color:
          light: "#f5f5f5"
          dark: "#08080c"
      spacing:
        padding: ["4rem", "0", "6rem", "0"]
---