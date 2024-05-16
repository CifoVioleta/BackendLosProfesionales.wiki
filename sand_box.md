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

Sí, la entidad Competence ya tiene una relación con Project a través de la propiedad competence en la entidad Project. La configuración que proporcioné en la entidad Project establece una relación ManyToOne con Competence, lo que significa que un proyecto está asociado con una sola competencia.

No necesitas realizar ninguna implementación adicional en la entidad Competence para manejar esta relación. Lo que hicimos fue establecer una relación desde Project hacia Competence, lo que permite que cada proyecto tenga una competencia asociada a él. La relación inversa, es decir, desde Competence hacia Project, ya está establecida mediante la relación entre Professional y Competence (Professional tiene muchas Competence).

Entonces, simplemente asegúrate de que la entidad Competence tenga la propiedad projectId que se está utilizando en la relación con Project como una clave externa. Esto asegurará que la relación entre Project y Competence se establezca correctamente en la base de datos.
