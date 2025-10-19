from flask import Flask, request, render_template_string
import numpy as np

app = Flask(__name__)

# HTML template
HTML_TEMPLATE = """
<!DOCTYPE html>
<html>
<head >
    <title>Quadratic Form to Canonical Form Calculator</title>
</head>
<body bgcolor="cholocate brown">
    <h1 style="font-family:monospace;">Quadratic Form Reducer</h1>
    <form method="POST" action="/calculate">
    <center>
        <label>a (coefficient of x²):</label>
        <input type="number" step="any" name="a" required><br>
        <label>h (coefficient of xy):</label>
        <input type="number" step="any" name="h" required><br>
        <label>b (coefficient of y²):</label>
        <input type="number" step="any" name="b" required><br>
        <br>
        <input type="submit" value="Calculate" >
    </form>
    </center>
    {% if result %}
    <h2>Results</h2>
    <p>Canonical Form: {{ result.canonical }}</p>
    <p>Orthogonal Matrix (Transformation):</p>
    <pre>{{ result.matrix }}</pre>
    {% endif %}
</body>
</html>
"""

@app.route('/')
def home():
    return render_template_string(HTML_TEMPLATE)

@app.route('/calculate', methods=['POST'])
def calculate():
    a = float(request.form['a'])
    h = float(request.form['h'])
    b = float(request.form['b'])
    
    # Symmetric matrix
    A = np.array([[a, h], [h, b]])
    
    # Eigenvalues and eigenvectors
    eigenvalues, eigenvectors = np.linalg.eigh(A)  # eigh for symmetric matrices
    
    # Canonical form
    canonical = f"{eigenvalues[0]:.3f} x'^2 + {eigenvalues[1]:.3f} y'^2"
    
    # Orthogonal matrix (eigenvectors)
    matrix = np.array2string(eigenvectors, formatter={'float_kind': lambda x: f"{x:.3f}"})
    
    result = {'canonical': canonical, 'matrix': matrix}
    return render_template_string(HTML_TEMPLATE, result=result)

if __name__ == '__main__':
    app.run(debug=True)