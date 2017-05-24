# ExyCSS - Header

## Introduction
Headers let you put usefull links to your page and logo / title.
Our header system is simple but rich.
## All code
```html
<header class="exy-header__container exy-color__red-600-back">
    <div class="exy-header__mobile-menu">
      <a class="exy-header__mobile-btn" href="#!"><i class="material-icons">menu</i></a>
    </div>
    <div class="exy-header__titler">
      <img src="https://exybore.github.io/img/exycss.png" alt="Logo" class="exy-header__logo exy-img__round" />
      <span class="exy-header__title">ExyCSS</span>
    </div>
    <div class="exy-header__link-container">
      <a href="#!" class="exy-header__link">Home</a>
      <a href="#!" class="exy-header__link">Git repo</a>
      <a href="#!" class="exy-header__link">Wiki</a>
    </div>
  </header>
  <ul class="exy-header__mobile-nav exy-color__red-500-back">
    <li><a href="#!" class="exy-header__link">Home</a></li>
    <li><a href="#!" class="exy-header__link">Git repo</a></li>
    <li><a href="#!" class="exy-header__link">Wiki</a></li>
    <li><a href="#!" class="exy-header__link exy-header__close-mobile" onclick="mobile_desactivate();"><i class="material-icons">close</i></a></li>
  </ul>
```
## Step by step
**1.** Add a main header element with the class `exy-header__container`
```html
<header class="exy-header__container">
</header>
```

**2.** If you want, you can add a background color with the corresponding class. Without it, the header will be transparent.
```html
<header class="exy-header__container">
</header>
```