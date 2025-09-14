CREATE DATABASE BibliotecaUniversitaria;
USE BibliotecaUniversitaria;

-- Tabela Aluno
CREATE TABLE Aluno (
    ra INT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE,
    telefone VARCHAR(15)
);

-- Tabela Livro
CREATE TABLE Livro (
    isbn VARCHAR(20) PRIMARY KEY,
    nome VARCHAR(150) NOT NULL,
    autor VARCHAR(100),
    paginas INT
);

-- Tabela Colaborador
CREATE TABLE Colaborador (
    cpf CHAR(11) PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE,
    cargo VARCHAR(50)
);

-- Tabela Emprestimo
CREATE TABLE Emprestimo (
    id INT AUTO_INCREMENT PRIMARY KEY,
    dataEmprestimo DATE NOT NULL,
    dataDevolucao DATE,
    ra INT,
    livroIsbn VARCHAR(20),
    colaboradorCpf CHAR(11),
    FOREIGN KEY (ra) REFERENCES Aluno(ra),
    FOREIGN KEY (livroIsbn) REFERENCES Livro(isbn),
    FOREIGN KEY (colaboradorCpf) REFERENCES Colaborador(cpf)
);
