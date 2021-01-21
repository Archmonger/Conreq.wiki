This guide is intended to help developers gain an understanding of how the code in Conreq works together to make a functional application.

## Setup Guide

Work in Progress

## Repository Structure

`manage.py` - Django development tool _(ex. running the development web server, creating databases, creating the admin user)_<br/>

`conreq/` - Main Django application<br/>
`conreq/settings.py` - Boot-time configuration and settings<br/>
`conreq/urls.py` - HTTP URL path handler _(relies on the `urls.py` and `views.py` within `conreq/apps/*` to render HTML)_<br/>
`conreq/asgi.py` - Websocket path handler<br/>
`conreq/utils/server_websockets.py` - Back-end websocket commands _(sends/receives json commands based on events)_<br/>
`conreq/static/client_websockets.js` - Front-end websocket commands _(sends/receives json commands based on events)_<br/>

`conreq/apps` - Django sub-applications _(ex. unique tabs within Conreq)_<br/>
`conreq/core` - Core back-end functionality _(ex. request logic, content discovery logic)_<br/>
`conreq/static/` - CSS, JavaScript, and Image files<br/>
`conreq/templates/` - HTML templates used by sub-application's `views.py` to generate web pages<br/>
`conreq/utils/` - Generic functions that can be used by their respective category<br/>

`resources/` - Branding and other miscellaneous files<br/>

## Top Level Explanation

Work in Progress

## Functional Flow

Work in Progress

## Core Functionality File Descriptions

Work in Progress
