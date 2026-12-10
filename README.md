# java-labsheet-11
java

import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import java.io.*;

// ==========================================
// MAIN CLASS - ALL 10 JAVA GUI PRACTICALS
// ==========================================

public class Main {

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> new MainMenu());
    }

    // ==========================================
    // MAIN MENU
    // ==========================================

    static class MainMenu extends JFrame {
        MainMenu() {
            setTitle("Java GUI Practicals - Q1 to Q10");
            setSize(450, 600);
            setLayout(new GridLayout(11, 1, 8, 8));

            add(new JLabel("JAVA GUI PRACTICALS", JLabel.CENTER));

            addButton("Q1. Student Registration (AWT)", () -> new Q1());
            addButton("Q2. Simple Calculator (AWT)", () -> new Q2());
            addButton("Q3. Student Login (Swing)", () -> new Q3());
            addButton("Q4. Student Marksheet (Swing)", () -> new Q4());
            addButton("Q5. Course Selection (Swing)", () -> new Q5());
            addButton("Q6. Employee Registration (AWT)", () -> new Q6());
            addButton("Q7. Temperature Converter (Swing)", () -> new Q7());
            addButton("Q8. Simple Notepad (Swing)", () -> new Q8());
            addButton("Q9. Student Feedback (Swing)", () -> new Q9());
            addButton("Q10. Mini Banking (Swing)", () -> new Q10());

            setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            setLocationRelativeTo(null);
            setVisible(true);
        }

        void addButton(String name, Runnable action) {
            JButton button = new JButton(name);
            button.addActionListener(e -> action.run());
            add(button);
        }
    }

    // ==========================================
    // Q1. STUDENT REGISTRATION FORM - AWT
    // ==========================================

    static class Q1 extends Frame implements ActionListener {
        TextField name, roll, course;
        Checkbox male, female;
        CheckboxGroup gender;
        Choice semester;
        Button submit, reset;

        Q1() {
            setTitle("Student Registration Form");
            setSize(400, 400);
            setLayout(new GridLayout(8, 2, 10, 10));

            add(new Label("Student Name:"));
            name = new TextField();
            add(name);

            add(new Label("Roll Number:"));
            roll = new TextField();
            add(roll);

            add(new Label("Course:"));
            course = new TextField();
            add(course);

            add(new Label("Gender:"));
            gender = new CheckboxGroup();
            male = new Checkbox("Male", gender, false);
            female = new Checkbox("Female", gender, false);

            Panel genderPanel = new Panel();
            genderPanel.add(male);
            genderPanel.add(female);
            add(genderPanel);

            add(new Label("Semester:"));
            semester = new Choice();
            for (int i = 1; i <= 8; i++)
                semester.add("Semester " + i);
            add(semester);

            submit = new Button("Submit");
            reset = new Button("Reset");
            add(submit);
            add(reset);

            submit.addActionListener(this);
            reset.addActionListener(this);

            addWindowListener(new WindowAdapter() {
                public void windowClosing(WindowEvent e) {
                    dispose();
                }
            });

            setLocationRelativeTo(null);
            setVisible(true);
        }

        public void actionPerformed(ActionEvent e) {
            if (e.getSource() == submit) {
                String g = gender.getSelectedCheckbox() == null
                        ? "Not selected"
                        : gender.getSelectedCheckbox().getLabel();

                String message = "Student Name: " + name.getText()
                        + "\nRoll Number: " + roll.getText()
                        + "\nCourse: " + course.getText()
                        + "\nGender: " + g
                        + "\nSemester: " + semester.getSelectedItem();

                JOptionPane.showMessageDialog(null, message);
            } else {
                name.setText("");
                roll.setText("");
                course.setText("");
                gender.setSelectedCheckbox(null);
                semester.select(0);
            }
        }
    }

    // ==========================================
    // Q2. SIMPLE CALCULATOR - AWT
    // ==========================================

    static class Q2 extends Frame implements ActionListener {
        TextField num1, num2, result;
        Button add, sub, mul, div;

        Q2() {
            setTitle("Simple Calculator");
            setSize(400, 300);
            setLayout(new GridLayout(5, 2, 10, 10));

            add(new Label("First Number:"));
            num1 = new TextField();
            add(num1);

            add(new Label("Second Number:"));
            num2 = new TextField();
            add(num2);

            add(new Label("Result:"));
            result = new TextField();
            result.setEditable(false);
            add(result);

            add = new Button("Addition");
            sub = new Button("Subtraction");
            mul = new Button("Multiplication");
            div = new Button("Division");

            add.addActionListener(this);
            sub.addActionListener(this);
            mul.addActionListener(this);
            div.addActionListener(this);

            add(add);
            add(sub);
            add(mul);
            add(div);

            addWindowListener(new WindowAdapter() {
                public void windowClosing(WindowEvent e) {
                    dispose();
                }
            });

            setLocationRelativeTo(null);
            setVisible(true);
        }

        public void actionPerformed(ActionEvent e) {
            try {
                double a = Double.parseDouble(num1.getText());
                double b = Double.parseDouble(num2.getText());
                double ans;

                if (e.getSource() == add)
                    ans = a + b;
                else if (e.getSource() == sub)
                    ans = a - b;
                else if (e.getSource() == mul)
                    ans = a * b;
                else {
                    if (b == 0) {
                        JOptionPane.showMessageDialog(this,
                                "Cannot divide by zero!");
                        return;
                    }
                    ans = a / b;
                }

                result.setText(String.valueOf(ans));

            } catch (NumberFormatException ex) {
                JOptionPane.showMessageDialog(this,
                        "Please enter valid numbers!");
            }
        }
    }

    // ==========================================
    // Q3. STUDENT LOGIN FORM - SWING
    // ==========================================

    static class Q3 extends JFrame implements ActionListener {
        JTextField username;
        JPasswordField password;
        JButton login, reset;

        Q3() {
            setTitle("Student Login Form");
            setSize(350, 220);
            setLayout(new GridLayout(3, 2, 10, 10));

            add(new JLabel("Username:"));
            username = new JTextField();
            add(username);

            add(new JLabel("Password:"));
            password = new JPasswordField();
            add(password);

            login = new JButton("Login");
            reset = new JButton("Reset");

            add(login);
            add(reset);

            login.addActionListener(this);
            reset.addActionListener(this);

            setDefaultCloseOperation(JFrame.DISPOSE_ON_CLOSE);
            setLocationRelativeTo(null);
            setVisible(true);
        }

        public void actionPerformed(ActionEvent e) {
            if (e.getSource() == login) {
                String user = username.getText();
                String pass = new String(password.getPassword());

                if (user.equals("student") && pass.equals("12345")) {
                    JOptionPane.showMessageDialog(this,
                            "Login Successful!");
                } else {
                    JOptionPane.showMessageDialog(this,
                            "Invalid Username or Password!");
                }
            } else {
                username.setText("");
                password.setText("");
            }
        }
    }

    // ==========================================
    // Q4. STUDENT MARKSHEET GUI - SWING
    // ==========================================

    static class Q4 extends JFrame implements ActionListener {
        JTextField[] marks = new JTextField[5];
        String[] subjects = {
                "English", "Mathematics", "Java",
                "DBMS", "Computer Networks"
        };

        JButton calculate;

        Q4() {
            setTitle("Student Marksheet");
            setSize(400, 350);
            setLayout(new GridLayout(6, 2, 10, 10));

            for (int i = 0; i < subjects.length; i++) {
                add(new JLabel(subjects[i] + " Marks:"));
                marks[i] = new JTextField();
                add(marks[i]);
            }

            calculate = new JButton("Calculate Result");
            calculate.addActionListener(this);
            add(calculate);

            setDefaultCloseOperation(JFrame.DISPOSE_ON_CLOSE);
            setLocationRelativeTo(null);
            setVisible(true);
        }

        public void actionPerformed(ActionEvent e) {
            try {
                int total = 0;
                boolean pass = true;

                for (JTextField field : marks) {
                    int m = Integer.parseInt(field.getText());

                    if (m < 0 || m > 100) {
                        JOptionPane.showMessageDialog(this,
                                "Marks must be between 0 and 100!");
                        return;
                    }

                    total += m;

                    if (m < 35)
                        pass = false;
                }

                double percentage = total / 5.0;
                String grade;

                if (!pass)
                    grade = "F";
                else if (percentage >= 90)
                    grade = "A+";
                else if (percentage >= 80)
                    grade = "A";
                else if (percentage >= 70)
                    grade = "B";
                else if (percentage >= 60)
                    grade = "C";
                else if (percentage >= 50)
                    grade = "D";
                else
                    grade = "E";

                String status = pass ? "PASS" : "FAIL";

                JOptionPane.showMessageDialog(this,
                        "Total Marks: " + total + "/500"
                                + "\nPercentage: " + percentage + "%"
                                + "\nGrade: " + grade
                                + "\nResult: " + status);

            } catch (NumberFormatException ex) {
                JOptionPane.showMessageDialog(this,
                        "Please enter valid marks in all subjects!");
            }
        }
    }

    // ==========================================
    // Q5. COURSE SELECTION FORM - SWING
    // ==========================================

    static class Q5 extends JFrame implements ActionListener {
        JTextField name;
        JComboBox<String> course;
        JRadioButton male, female;
        ButtonGroup gender;
        JCheckBox java, dbms, python, networking;
        JButton submit, reset;

        Q5() {
            setTitle("Course Selection Form");
            setSize(400, 400);
            setLayout(new GridLayout(7, 2, 10, 10));

            add(new JLabel("Student Name:"));
            name = new JTextField();
            add(name);

            add(new JLabel("Course:"));
            course = new JComboBox<>(new String[]{
                    "BCA", "BBA", "B.Tech", "MCA", "MBA"
            });
            add(course);

            add(new JLabel("Gender:"));
            JPanel genderPanel = new JPanel();
            male = new JRadioButton("Male");
            female = new JRadioButton("Female");

            gender = new ButtonGroup();
            gender.add(male);
            gender.add(female);

            genderPanel.add(male);
            genderPanel.add(female);
            add(genderPanel);

            add(new JLabel("Subjects:"));
            JPanel subjectPanel = new JPanel();
            java = new JCheckBox("Java");
            dbms = new JCheckBox("DBMS");
            python = new JCheckBox("Python");
            networking = new JCheckBox("Networking");

            subjectPanel.add(java);
            subjectPanel.add(dbms);
            subjectPanel.add(python);
            subjectPanel.add(networking);
            add(subjectPanel);

            submit = new JButton("Submit");
            reset = new JButton("Reset");
            add(submit);
            add(reset);

            submit.addActionListener(this);
            reset.addActionListener(this);

            setDefaultCloseOperation(JFrame.DISPOSE_ON_CLOSE);
            setLocationRelativeTo(null);
            setVisible(true);
        }

        public void actionPerformed(ActionEvent e) {
            if (e.getSource() == submit) {
                String g = male.isSelected() ? "Male"
                        : female.isSelected() ? "Female" : "Not selected";

                String selected = "";
                if (java.isSelected()) selected += "Java, ";
                if (dbms.isSelected()) selected += "DBMS, ";
                if (python.isSelected()) selected += "Python, ";
                if (networking.isSelected()) selected += "Networking, ";

                if (selected.isEmpty())
                    selected = "No subjects selected";
                else
                    selected = selected.substring(0, selected.length() - 2);

                JOptionPane.showMessageDialog(this,
                        "Name: " + name.getText()
                                + "\nCourse: " + course.getSelectedItem()
                                + "\nGender: " + g
                                + "\nSubjects: " + selected);

            } else {
                name.setText("");
                course.setSelectedIndex(0);
                gender.clearSelection();
                java.setSelected(false);
                dbms.setSelected(false);
                python.setSelected(false);
                networking.setSelected(false);
            }
        }
    }

    // ==========================================
    // Q6. EMPLOYEE REGISTRATION FORM - AWT
    // ==========================================

    static class Q6 extends Frame implements ActionListener {
        TextField id, name, designation, salary;
        Choice department;
        Checkbox male, female;
        CheckboxGroup gender;
        TextArea output;
        Button submit, clear;

        Q6() {
            setTitle("Employee Registration Form");
            setSize(500, 500);
            setLayout(new BorderLayout(10, 10));

            Panel form = new Panel(new GridLayout(7, 2, 8, 8));

            form.add(new Label("Employee ID:"));
            id = new TextField();
            form.add(id);

            form.add(new Label("Employee Name:"));
            name = new TextField();
            form.add(name);

            form.add(new Label("Department:"));
            department = new Choice();
            department.add("HR");
            department.add("IT");
            department.add("Finance");
            department.add("Sales");
            department.add("Marketing");
            form.add(department);

            form.add(new Label("Designation:"));
            designation = new TextField();
            form.add(designation);

            form.add(new Label("Salary:"));
            salary = new TextField();
            form.add(salary);

            form.add(new Label("Gender:"));
            gender = new CheckboxGroup();
            male = new Checkbox("Male", gender, false);
            female = new Checkbox("Female", gender, false);

            Panel genderPanel = new Panel();
            genderPanel.add(male);
            genderPanel.add(female);
            form.add(genderPanel);

            submit = new Button("Submit");
            clear = new Button("Clear");
            form.add(submit);
            form.add(clear);

            output = new TextArea(5, 40);
            output.setEditable(false);

            add(form, BorderLayout.NORTH);
            add(output, BorderLayout.CENTER);

            submit.addActionListener(this);
            clear.addActionListener(this);

            addWindowListener(new WindowAdapter() {
                public void windowClosing(WindowEvent e) {
                    dispose();
                }
            });

            setLocationRelativeTo(null);
            setVisible(true);
        }

        public void actionPerformed(ActionEvent e) {
            if (e.getSource() == submit) {
                try {
                    double sal = Double.parseDouble(salary.getText());

                    if (sal < 0) {
                        JOptionPane.showMessageDialog(this,
                                "Salary cannot be negative!");
                        return;
                    }

                    String g = gender.getSelectedCheckbox() == null
                            ? "Not selected"
                            : gender.getSelectedCheckbox().getLabel();

                    output.setText(
                            "Employee ID: " + id.getText()
                                    + "\nName: " + name.getText()
                                    + "\nDepartment: " + department.getSelectedItem()
                                    + "\nDesignation: " + designation.getText()
                                    + "\nSalary: " + sal
                                    + "\nGender: " + g
                    );

                } catch (NumberFormatException ex) {
                    JOptionPane.showMessageDialog(this,
                            "Enter a valid salary!");
                }

            } else {
                id.setText("");
                name.setText("");
                designation.setText("");
                salary.setText("");
                department.select(0);
                gender.setSelectedCheckbox(null);
                output.setText("");
            }
        }
    }

    // ==========================================
    // Q7. TEMPERATURE CONVERTER - SWING
    // ==========================================

    static class Q7 extends JFrame implements ActionListener {
        JTextField temperature, result;
        JRadioButton cToF, fToC;
        ButtonGroup group;
        JButton convert, clear;

        Q7() {
            setTitle("Temperature Converter");
            setSize(400, 300);
            setLayout(new GridLayout(5, 2, 10, 10));

            add(new JLabel("Enter Temperature:"));
            temperature = new JTextField();
            add(temperature);

            add(new JLabel("Conversion:"));

            JPanel radioPanel = new JPanel();
            cToF = new JRadioButton("Celsius to Fahrenheit", true);
            fToC = new JRadioButton("Fahrenheit to Celsius");

            group = new ButtonGroup();
            group.add(cToF);
            group.add(fToC);

            radioPanel.add(cToF);
            radioPanel.add(fToC);
            add(radioPanel);

            add(new JLabel("Result:"));
            result = new JTextField();
            result.setEditable(false);
            add(result);

            convert = new JButton("Convert");
            clear = new JButton("Clear");

            add(convert);
            add(clear);

            convert.addActionListener(this);
            clear.addActionListener(this);

            setDefaultCloseOperation(JFrame.DISPOSE_ON_CLOSE);
            setLocationRelativeTo(null);
            setVisible(true);
        }

        public void actionPerformed(ActionEvent e) {
            if (e.getSource() == convert) {
                try {
                    double temp = Double.parseDouble(temperature.getText());
                    double ans;

                    if (cToF.isSelected()) {
                        ans = (temp * 9 / 5) + 32;
                        result.setText(ans + " Fahrenheit");
                    } else {
                        ans = (temp - 32) * 5 / 9;
                        result.setText(ans + " Celsius");
                    }

                } catch (NumberFormatException ex) {
                    JOptionPane.showMessageDialog(this,
                            "Please enter a valid temperature!");
                }

            } else {
                temperature.setText("");
                result.setText("");
                cToF.setSelected(true);
            }
        }
    }

    // ==========================================
    // Q8. SIMPLE NOTEPAD - SWING
    // ==========================================

    static class Q8 extends JFrame implements ActionListener {
        JTextArea textArea;
        JFileChooser fileChooser;
        File currentFile;

        JMenuItem newItem, openItem, saveItem, exitItem;

        Q8() {
            setTitle("Simple Notepad");
            setSize(600, 500);

            textArea = new JTextArea();
            JScrollPane scrollPane = new JScrollPane(textArea);
            add(scrollPane);

            JMenuBar menuBar = new JMenuBar();
            JMenu fileMenu = new JMenu("File");

            newItem = new JMenuItem("New");
            openItem = new JMenuItem("Open");
            saveItem = new JMenuItem("Save");
            exitItem = new JMenuItem("Exit");

            fileMenu.add(newItem);
            fileMenu.add(openItem);
            fileMenu.add(saveItem);
            fileMenu.addSeparator();
            fileMenu.add(exitItem);

            menuBar.add(fileMenu);
            setJMenuBar(menuBar);

            newItem.addActionListener(this);
            openItem.addActionListener(this);
            saveItem.addActionListener(this);
            exitItem.addActionListener(this);

            fileChooser = new JFileChooser();

            setDefaultCloseOperation(JFrame.DISPOSE_ON_CLOSE);
            setLocationRelativeTo(null);
            setVisible(true);
        }

        public void actionPerformed(ActionEvent e) {
            if (e.getSource() == newItem) {
                textArea.setText("");
                currentFile = null;

            } else if (e.getSource() == openItem) {
                int choice = fileChooser.showOpenDialog(this);

                if (choice == JFileChooser.APPROVE_OPTION) {
                    currentFile = fileChooser.getSelectedFile();

                    try (BufferedReader reader =
                                 new BufferedReader(new FileReader(currentFile))) {

                        textArea.setText("");
                        String line;

                        while ((line = reader.readLine()) != null) {
                            textArea.append(line + "\n");
                        }

                    } catch (IOException ex) {
                        JOptionPane.showMessageDialog(this,
                                "Error opening file: " + ex.getMessage());
                    }
                }

            } else if (e.getSource() == saveItem) {
                if (currentFile == null) {
                    int choice = fileChooser.showSaveDialog(this);

                    if (choice != JFileChooser.APPROVE_OPTION)
                        return;

                    currentFile = fileChooser.getSelectedFile();
                }

                try (BufferedWriter writer =
                             new BufferedWriter(new FileWriter(currentFile))) {

                    writer.write(textArea.getText());

                    JOptionPane.showMessageDialog(this,
                            "File Saved Successfully!");

                } catch (IOException ex) {
                    JOptionPane.showMessageDialog(this,
                            "Error saving file: " + ex.getMessage());
                }

            } else if (e.getSource() == exitItem) {
                dispose();
            }
        }
    }

    // ==========================================
    // Q9. STUDENT FEEDBACK FORM - SWING
    // ==========================================

    static class Q9 extends JFrame implements ActionListener {
        JTextField name, roll, course;
        JRadioButton excellent, veryGood, good, average, poor;
        ButtonGroup rating;
        JCheckBox teaching, laboratory, material, assignments;
        JTextArea comments;
        JButton submit, reset;

        Q9() {
            setTitle("Student Feedback Form");
            setSize(550, 550);
            setLayout(new BorderLayout(10, 10));

            JPanel form = new JPanel(new GridLayout(0, 2, 8, 8));

            form.add(new JLabel("Student Name:"));
            name = new JTextField();
            form.add(name);

            form.add(new JLabel("Roll Number:"));
            roll = new JTextField();
            form.add(roll);

            form.add(new JLabel("Course:"));
            course = new JTextField();
            form.add(course);

            form.add(new JLabel("Rating:"));

            JPanel ratingPanel = new JPanel();
            excellent = new JRadioButton("Excellent");
            veryGood = new JRadioButton("Very Good");
            good = new JRadioButton("Good");
            average = new JRadioButton("Average");
            poor = new JRadioButton("Poor");

            rating = new ButtonGroup();
            rating.add(excellent);
            rating.add(veryGood);
            rating.add(good);
            rating.add(average);
            rating.add(poor);

            ratingPanel.add(excellent);
            ratingPanel.add(veryGood);
            ratingPanel.add(good);
            ratingPanel.add(average);
            ratingPanel.add(poor);

            form.add(ratingPanel);

            form.add(new JLabel("Feedback Areas:"));

            JPanel checkPanel = new JPanel();
            teaching = new JCheckBox("Teaching");
            laboratory = new JCheckBox("Laboratory");
            material = new JCheckBox("Course Material");
            assignments = new JCheckBox("Assignments");

            checkPanel.add(teaching);
            checkPanel.add(laboratory);
            checkPanel.add(material);
            checkPanel.add(assignments);

            form.add(checkPanel);

            form.add(new JLabel("Comments:"));
            comments = new JTextArea(4, 20);
            form.add(new JScrollPane(comments));

            submit = new JButton("Submit");
            reset = new JButton("Reset");

            form.add(submit);
            form.add(reset);

            add(form, BorderLayout.CENTER);

            submit.addActionListener(this);
            reset.addActionListener(this);

            setDefaultCloseOperation(JFrame.DISPOSE_ON_CLOSE);
            setLocationRelativeTo(null);
            setVisible(true);
        }

        public void actionPerformed(ActionEvent e) {
            if (e.getSource() == submit) {
                String r = "Not selected";

                if (excellent.isSelected()) r = "Excellent";
                else if (veryGood.isSelected()) r = "Very Good";
                else if (good.isSelected()) r = "Good";
                else if (average.isSelected()) r = "Average";
                else if (poor.isSelected()) r = "Poor";

                String feedback = "";
                if (teaching.isSelected()) feedback += "Teaching, ";
                if (laboratory.isSelected()) feedback += "Laboratory, ";
                if (material.isSelected()) feedback += "Course Material, ";
                if (assignments.isSelected()) feedback += "Assignments, ";

                if (feedback.isEmpty())
                    feedback = "None selected";
                else
                    feedback = feedback.substring(0, feedback.length() - 2);

                JOptionPane.showMessageDialog(this,
                        "Student Name: " + name.getText()
                                + "\nRoll Number: " + roll.getText()
                                + "\nCourse: " + course.getText()
                                + "\nRating: " + r
                                + "\nFeedback Areas: " + feedback
                                + "\nComments: " + comments.getText());

            } else {
                name.setText("");
                roll.setText("");
                course.setText("");
                rating.clearSelection();
                teaching.setSelected(false);
                laboratory.setSelected(false);
                material.setSelected(false);
                assignments.setSelected(false);
                comments.setText("");
            }
        }
    }

    // ==========================================
    // Q10. MINI BANKING APPLICATION - SWING
    // ==========================================

    static class Q10 extends JFrame implements ActionListener {
        JTextField account, name, balance, amount;
        JButton deposit, withdraw, check, clear;

        Q10() {
            setTitle("Mini Banking Application");
            setSize(450, 350);
            setLayout(new GridLayout(6, 2, 10, 10));

            add(new JLabel("Account Number:"));
            account = new JTextField();
            add(account);

            add(new JLabel("Customer Name:"));
            name = new JTextField();
            add(name);

            add(new JLabel("Current Balance:"));
            balance = new JTextField("0");
            balance.setEditable(false);
            add(balance);

            add(new JLabel("Amount:"));
            amount = new JTextField();
            add(amount);

            deposit = new JButton("Deposit");
            withdraw = new JButton("Withdraw");
            check = new JButton("Check Balance");
            clear = new JButton("Clear");

            add(deposit);
            add(withdraw);
            add(check);
            add(clear);

            deposit.addActionListener(this);
            withdraw.addActionListener(this);
            check.addActionListener(this);
            clear.addActionListener(this);

            setDefaultCloseOperation(JFrame.DISPOSE_ON_CLOSE);
            setLocationRelativeTo(null);
            setVisible(true);
        }

        public void actionPerformed(ActionEvent e) {
            if (e.getSource() == clear) {
                account.setText("");
                name.setText("");
                balance.setText("0");
                amount.setText("");
                return;
            }

            if (account.getText().trim().isEmpty()
                    || name.getText().trim().isEmpty()) {
                JOptionPane.showMessageDialog(this,
                        "Please enter Account Number and Customer Name!");
                return;
            }

            try {
                double currentBalance =
                        Double.parseDouble(balance.getText());

                if (e.getSource() == check) {
                    JOptionPane.showMessageDialog(this,
                            "Account Number: " + account.getText()
                                    + "\nCustomer Name: " + name.getText()
                                    + "\nCurrent Balance: " + currentBalance);
                    return;
                }

                double value = Double.parseDouble(amount.getText());

                if (value <= 0) {
                    JOptionPane.showMessageDialog(this,
                            "Amount must be greater than zero!");
                    return;
                }

                if (e.getSource() == deposit) {
                    currentBalance += value;
                    balance.setText(String.valueOf(currentBalance));

                    JOptionPane.showMessageDialog(this,
                            "Amount Deposited Successfully!");

                } else if (e.getSource() == withdraw) {
                    if (value <= currentBalance) {
                        currentBalance -= value;
                        balance.setText(String.valueOf(currentBalance));

                        JOptionPane.showMessageDialog(this,
                                "Amount Withdrawn Successfully!");
                    } else {
                        JOptionPane.showMessageDialog(this,
                                "Insufficient Balance!");
                    }
                }

                amount.setText("");

            } catch (NumberFormatException ex) {
                JOptionPane.showMessageDialog(this,
                        "Please enter a valid amount!");
            }
        }
    }
}
