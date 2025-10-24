# Installation

    git clone https://github.com/calledarian/markitdown.git
    cd markitdown

    uv venv --python=3.12 .venv (Created a virtual environment (isolated Python workspace))
    source .venv/bin/activate (Activated that venv.)
    
    pip install "markitdown[pdf]" || pip install "markitdown[all]"

# Usage

    markitdown path-to-input.pdf > path-to-output.md
