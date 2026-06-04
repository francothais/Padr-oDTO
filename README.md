# Padr-oDTO

public class Estudante {

    private int id;
    private String nome;
    private String matricula;
    private int idade;
    private String curso;

    public Estudante(int id, String nome, String matricula, int idade, String curso) {
        this.id = id;
        this.nome = nome;
        this.matricula = matricula;
        this.idade = idade;
        this.curso = curso;
    }

    public int getId() {
        return id;
    }

    public String getNome() {
        return nome;
    }

    public String getMatricula() {
        return matricula;
    }

    public int getIdade() {
        return idade;
    }

    public String getCurso() {
        return curso;
    }

    public void setNome(String nome) {
        this.nome = nome;
    }

    public void setMatricula(String matricula) {
        this.matricula = matricula;
    }

    public void setIdade(int idade) {
        this.idade = idade;
    }

    public void setCurso(String curso) {
        this.curso = curso;
    }

    @Override
    public String toString() {
        return "ID: " + id +
                " | Nome: " + nome +
                " | Matrícula: " + matricula +
                " | Idade: " + idade +
                " | Curso: " + curso;
    }
}



import java.util.ArrayList;
import java.util.List;

public class Disciplina {

    private int id;
    private String nome;
    private String codigo;
    private int cargaHoraria;
    private String professor;

    private List<Estudante> estudantes;

    public Disciplina(int id, String nome, String codigo,
                      int cargaHoraria, String professor) {

        this.id = id;
        this.nome = nome;
        this.codigo = codigo;
        this.cargaHoraria = cargaHoraria;
        this.professor = professor;

        estudantes = new ArrayList<>();
    }

    public int getId() {
        return id;
    }

    public String getNome() {
        return nome;
    }

    public String getCodigo() {
        return codigo;
    }

    public int getCargaHoraria() {
        return cargaHoraria;
    }

    public String getProfessor() {
        return professor;
    }

    public List<Estudante> getEstudantes() {
        return estudantes;
    }

    public void setNome(String nome) {
        this.nome = nome;
    }

    public void setCodigo(String codigo) {
        this.codigo = codigo;
    }

    public void setCargaHoraria(int cargaHoraria) {
        this.cargaHoraria = cargaHoraria;
    }

    public void setProfessor(String professor) {
        this.professor = professor;
    }

    public void adicionarEstudante(Estudante estudante) {
        estudantes.add(estudante);
    }

    @Override
    public String toString() {
        return "ID: " + id +
                " | Nome: " + nome +
                " | Código: " + codigo +
                " | Carga Horária: " + cargaHoraria +
                " | Professor: " + professor;
    }
}



public class EstudanteDTO {

    public int id;
    public String nome;
    public String matricula;
    public int idade;
    public String curso;

    public EstudanteDTO(int id, String nome,
                        String matricula,
                        int idade,
                        String curso) {

        this.id = id;
        this.nome = nome;
        this.matricula = matricula;
        this.idade = idade;
        this.curso = curso;
    }
}



public class DisciplinaDTO {

    public int id;
    public String nome;
    public String codigo;
    public int cargaHoraria;
    public String professor;

    public DisciplinaDTO(int id,
                         String nome,
                         String codigo,
                         int cargaHoraria,
                         String professor) {

        this.id = id;
        this.nome = nome;
        this.codigo = codigo;
        this.cargaHoraria = cargaHoraria;
        this.professor = professor;
    }
}


import java.util.ArrayList;
import java.util.List;

public class SistemaService {

    private List<Estudante> estudantes;
    private List<Disciplina> disciplinas;

    public SistemaService() {

        estudantes = new ArrayList<>();
        disciplinas = new ArrayList<>();
    }

    // CADASTRAR ESTUDANTE
    public void cadastrarEstudante(EstudanteDTO dto) {

        Estudante estudante = new Estudante(
                dto.id,
                dto.nome,
                dto.matricula,
                dto.idade,
                dto.curso
        );

        estudantes.add(estudante);
    }

    // CADASTRAR DISCIPLINA
    public void cadastrarDisciplina(DisciplinaDTO dto) {

        Disciplina disciplina = new Disciplina(
                dto.id,
                dto.nome,
                dto.codigo,
                dto.cargaHoraria,
                dto.professor
        );

        disciplinas.add(disciplina);
    }

    // BUSCAR ESTUDANTE
    public Estudante buscarEstudante(int id) {

        for (Estudante e : estudantes) {

            if (e.getId() == id) {
                return e;
            }
        }

        return null;
    }

    // BUSCAR DISCIPLINA
    public Disciplina buscarDisciplina(int id) {

        for (Disciplina d : disciplinas) {

            if (d.getId() == id) {
                return d;
            }
        }

        return null;
    }

    // EDITAR ESTUDANTE
    public void editarEstudante(int id,
                                String nome,
                                String matricula,
                                int idade,
                                String curso) {

        Estudante e = buscarEstudante(id);

        if (e != null) {

            e.setNome(nome);
            e.setMatricula(matricula);
            e.setIdade(idade);
            e.setCurso(curso);
        }
    }

    //EDITAR DISCIPLINA
    public void editarDisciplina(int id,
                                 String nome,
                                 String codigo,
                                 int cargaHoraria,
                                 String professor) {

        Disciplina d = buscarDisciplina(id);

        if (d != null) {

            d.setNome(nome);
            d.setCodigo(codigo);
            d.setCargaHoraria(cargaHoraria);
            d.setProfessor(professor);
        }
    }

    // INSERIR ESTUDANTE NA DISCIPLINA
    public void inserirEstudanteNaDisciplina(int idEstudante,
                                             int idDisciplina) {

        Estudante e = buscarEstudante(idEstudante);
        Disciplina d = buscarDisciplina(idDisciplina);

        if (e != null && d != null) {

            d.adicionarEstudante(e);
        }
    }

    // LISTAR ESTUDANTES
    public List<Estudante> listarEstudantes() {
        return estudantes;
    }

    // LISTAR DISCIPLINAS
    public List<Disciplina> listarDisciplinas() {
        return disciplinas;
    }
}




import java.util.Scanner;

public class Main {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        SistemaService sistema = new SistemaService();

        int opcao;

        do {

            System.out.println("\n===== MENU =====");
            System.out.println("1 - Cadastrar Disciplina");
            System.out.println("2 - Cadastrar Estudante");
            System.out.println("3 - Inserir estudante na disciplina");
            System.out.println("4 - Listar");
            System.out.println("5 - Editar Disciplina");
            System.out.println("6 - Editar Estudante");
            System.out.println("7 - Sair");

            System.out.print("Escolha: ");
            opcao = sc.nextInt();
            sc.nextLine();

            switch (opcao) {

                case 1:

                    System.out.print("ID: ");
                    int idD = sc.nextInt();
                    sc.nextLine();

                    System.out.print("Nome: ");
                    String nomeD = sc.nextLine();

                    System.out.print("Código: ");
                    String codigo = sc.nextLine();

                    System.out.print("Carga Horária: ");
                    int carga = sc.nextInt();
                    sc.nextLine();

                    System.out.print("Professor: ");
                    String professor = sc.nextLine();

                    DisciplinaDTO disciplinaDTO =
                            new DisciplinaDTO(
                                    idD,
                                    nomeD,
                                    codigo,
                                    carga,
                                    professor
                            );

                    sistema.cadastrarDisciplina(disciplinaDTO);

                    System.out.println("Disciplina cadastrada!");
                    break;

                case 2:

                    System.out.print("ID: ");
                    int idE = sc.nextInt();
                    sc.nextLine();

                    System.out.print("Nome: ");
                    String nomeE = sc.nextLine();

                    System.out.print("Matrícula: ");
                    String matricula = sc.nextLine();

                    System.out.print("Idade: ");
                    int idade = sc.nextInt();
                    sc.nextLine();

                    System.out.print("Curso: ");
                    String curso = sc.nextLine();

                    EstudanteDTO estudanteDTO =
                            new EstudanteDTO(
                                    idE,
                                    nomeE,
                                    matricula,
                                    idade,
                                    curso
                            );

                    sistema.cadastrarEstudante(estudanteDTO);

                    System.out.println("Estudante cadastrado!");
                    break;

                case 3:

                    System.out.print("ID do estudante: ");
                    int idEst = sc.nextInt();

                    System.out.print("ID da disciplina: ");
                    int idDisc = sc.nextInt();

                    sistema.inserirEstudanteNaDisciplina(idEst, idDisc);

                    System.out.println("Estudante inserido!");
                    break;

                case 4:

                    System.out.println("\n--- DISCIPLINAS ---");

                    for (Disciplina d :
                            sistema.listarDisciplinas()) {

                        System.out.println(d);

                        for (Estudante e :
                                d.getEstudantes()) {

                            System.out.println(" -> " + e);
                        }
                    }

                    System.out.println("\n--- ESTUDANTES ---");

                    for (Estudante e :
                            sistema.listarEstudantes()) {

                        System.out.println(e);
                    }

                    break;

                case 5:

                    System.out.print("ID da disciplina: ");
                    int editDisc = sc.nextInt();
                    sc.nextLine();

                    System.out.print("Novo nome: ");
                    String novoNomeD = sc.nextLine();

                    System.out.print("Novo código: ");
                    String novoCodigo = sc.nextLine();

                    System.out.print("Nova carga horária: ");
                    int novaCarga = sc.nextInt();
                    sc.nextLine();

                    System.out.print("Novo professor: ");
                    String novoProfessor = sc.nextLine();

                    sistema.editarDisciplina(
                            editDisc,
                            novoNomeD,
                            novoCodigo,
                            novaCarga,
                            novoProfessor
                    );

                    System.out.println("Disciplina editada!");
                    break;

                case 6:

                    System.out.print("ID do estudante: ");
                    int editEst = sc.nextInt();
                    sc.nextLine();

                    System.out.print("Novo nome: ");
                    String novoNomeE = sc.nextLine();

                    System.out.print("Nova matrícula: ");
                    String novaMatricula = sc.nextLine();

                    System.out.print("Nova idade: ");
                    int novaIdade = sc.nextInt();
                    sc.nextLine();

                    System.out.print("Novo curso: ");
                    String novoCurso = sc.nextLine();

                    sistema.editarEstudante(
                            editEst,
                            novoNomeE,
                            novaMatricula,
                            novaIdade,
                            novoCurso
                    );

                    System.out.println("Estudante editado!");
                    break;

                case 7:

                    System.out.println("Encerrando...");
                    break;

                default:

                    System.out.println("Opção inválida.");
            }

        } while (opcao != 7);

        sc.close();
    }
}
