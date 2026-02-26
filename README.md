<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SOTIC Landscaping & Irrigation</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">

<style>

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Poppins', sans-serif;
}

body {
    background: #f4f8f2;
    color: #333;
}

/* HEADER */
header {
    background: #1f4d2e;
    color: white;
    padding: 20px;
    text-align: center;
}

header h1 {
    font-size: 32px;
}

header p {
    font-weight: 300;
}

/* NAV */
nav {
    background: #163824;
    padding: 12px;
    text-align: center;
}

nav a {
    color: white;
    margin: 0 20px;
    text-decoration: none;
    font-weight: 500;
}

nav a:hover {
    color: #a5d6a7;
}

/* HERO */
.hero {
    position: relative;
    background: url('https://images.unsplash.com/photo-1501004318641-b39e6451bec6') center/cover no-repeat;
    height: 90vh;
    display: flex;
    justify-content: center;
    align-items: center;
    text-align: center;
    color: white;
}

.hero::before {
    content: "";
    position: absolute;
    inset: 0;
    background: rgba(0,0,0,0.6);
}

.hero-content {
    position: relative;
    max-width: 800px;
}

.hero h2 {
    font-size: 42px;
    margin-bottom: 20px;
}

.hero p {
    font-size: 18px;
    margin-bottom: 20px;
}

.btn {
    background: #2e7d32;
    padding: 12px 30px;
    color: white;
    text-decoration: none;
    border-radius: 6px;
}

.btn:hover {
    background: #1b5e20;
}

/* SECTIONS */
section {
    padding: 70px 20px;
    max-width: 1100px;
    margin: auto;
    text-align: center;
}

h2 {
    margin-bottom: 30px;
    font-size: 32px;
    color: #1f4d2e;
}

/* SERVICES */
.services {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
}

.card {
    background: white;
    padding: 25px;
    border-radius: 10px;
    box-shadow: 0 4px 15px rgba(0,0,0,0.1);
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-8px);
}

/* OFFER */
.offer {
    background: #1f4d2e;
    color: white;
    padding: 50px 20px;
}

.offer h3 {
    font-size: 36px;
    margin-top: 10px;
    color: #a5d6a7;
}

/* TESTIMONIALS */
.testimonials {
    background: #f0f5ed;
}

.testimonial-box {
    background: white;
    padding: 25px;
    border-radius: 10px;
    margin: 15px;
    display: inline-block;
    
