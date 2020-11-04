# Development Guide

This guide is intended to help developers gain an understanding of how the code in Conreq works together to make a functional application.

## Setup Guide

Work in Progress

## Repository Structure

`manage.py` - Django development tool _(ex. running the development web server, creating databases, creating the admin user)_<br/>

`conreq/` - Main Django application<br/>
`conreq/settings.py` - Django boot-time settings<br/>
`conreq/wsgi.py` - Django HTTP handler _(forwards page renders based on what is contained within `urls.py`)_<br/>
`conreq/urls.py` - Django HTTP URL path interpreter _(uses a sub-application's `urls.py` and `views.py` to render HTML)_<br/>
`conreq/asgi.py` - Django Websocket handler _(currently forwards requests to `websockets.py`)_<br/>
`conreq/websockets.py` - Django Websocket command interpreter _(determines a websocket response based on what command was provided)_<br/>

`conreq/apps` - Django sub-applications _(ex. unique tabs within Conreq)_<br/>
`conreq/core` - Core back-end functionality _(ex. request logic, content discovery logic)_<br/>

`resources/` - Branding and other miscellaneous files<br/>
`static/` - CSS, JavaScript, and Image files<br/>
`templates/` - HTML templates used by sub-application's `views.py` to generate web pages<br/>

## Top Level Explanation

Work in Progress

## Functional Flow

Work in Progress

## Core Functionality File Descriptions

Work in Progress
