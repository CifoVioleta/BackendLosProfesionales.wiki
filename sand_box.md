## Project
```
import javax.persistence.*;

@Entity
public class Project {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long projectId;

    @ManyToOne
    @JoinColumn(name = "employer_id")
    private Employer employer;

    @ManyToOne
    @JoinColumn(name = "professional_id")
    private Professional professional;

    @ManyToOne
    @JoinColumn(name = "competence_id")
    private Competence competence;

    private String projectState;

    // Aquí puedes manejar las fechas del proyecto como mejor se adapte a tu caso
    // Por ejemplo, puedes usar LocalDate o Date, o incluso una entidad separada si es necesario
    private Long[] projectDates;

    // Constructor, getters y setters
}
```

## Employer
````
import javax.persistence.*;
import java.util.List;

@Entity
public class Employer {

    @Id
    private String dniNif;

    private String companyName;
    private String cif;

    @OneToMany(mappedBy = "employer")
    private List<Project> projects;

    // Constructor, getters y setters
}

## Professional 
import javax.persistence.*;
import java.util.List;

@Entity
public class Professional {

    @Id
    private String dniNif;

    private String companyName;

    @OneToMany(mappedBy = "professional")
    private List<Project> projects;

    // Constructor, getters y setters
}
````
## Competence 
````
import javax.persistence.*;
import java.util.List;

@Entity
public class Competence {

    @Id
    private String competenceId;

    private String typeOfCompetence;
    private String description;
    private String competenceState;

    @ManyToOne
    @JoinColumn(name = "professional_dniNif")
    private Professional professional;

    // Constructor, getters y setters
}
````
