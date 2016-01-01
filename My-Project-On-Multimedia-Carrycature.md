(`
import javax.swing.*;
import javax.swing.event.*;
import java.awt.event.*;
import javax.swing.border.*;
import java.io.*;
import java.awt.print.*;
import java.awt.*;
import java.net.*;
import java.util.*;//Iterator.*;
import javax.imageio.*;

//This class handles all the GUI aspect of the system
public class MainClass extends JFrame implements ActionListener, ChangeListener {
    
    public MainClass() {
        ShowSplashScreen(this);
        initComponents();
    }
    
    //builds the GUI
    private void initComponents() {
        group = new javax.swing.ButtonGroup();
        group1 = new javax.swing.ButtonGroup();
        splitPane = new javax.swing.JSplitPane();
        original_panel = new javax.swing.JPanel();
        caricature_panel = new javax.swing.JPanel();
        bottomPanel = new javax.swing.JPanel();
        original = new javax.swing.JLabel();
        ready = new javax.swing.JButton();
        caricature = new javax.swing.JLabel();
        topPanel = new javax.swing.JPanel();     
        noiseBtn = new javax.swing.JToggleButton();
        slider = new javax.swing.JSlider();
        automaticBtn = new javax.swing.JRadioButton();
        manualBtn = new javax.swing.JRadioButton();
        openBtn = new javax.swing.JButton();
        reset = new javax.swing.JButton();
        iconLabel = new javax.swing.JLabel();
        select = new javax.swing.JLabel();
        shown = new javax.swing.JLabel();
        label = new javax.swing.JLabel();
        undo = new javax.swing.JButton();
        border = new javax.swing.JLabel();
        MenuBar = new javax.swing.JMenuBar();
        fileMenu = new javax.swing.JMenu();
        Open = new javax.swing.JMenuItem();
        jSeparator1 = new javax.swing.JSeparator();
        saveJpg = new javax.swing.JMenuItem();
        saveAsXML = new javax.swing.JMenuItem();
        jSeparator2 = new javax.swing.JSeparator();
        print = new javax.swing.JMenuItem();
        jSeparator3 = new javax.swing.JSeparator();
        exit = new javax.swing.JMenuItem();
        modeMenu = new javax.swing.JMenu();
        automatic = new javax.swing.JRadioButtonMenuItem();
        manual = new javax.swing.JRadioButtonMenuItem();
        measure = new javax.swing.JCheckBoxMenuItem();
        jSeparator4 = new javax.swing.JSeparator();
        option = new javax.swing.JMenu();
        help = new javax.swing.JMenu();
       
        addWindowListener(new java.awt.event.WindowAdapter() {
            public void windowClosing(java.awt.event.WindowEvent evt) {
                exitForm(evt);
            }
        });
        this.setTitle("Soda Cartoon");
        this.setResizable(false);
        this.setIconImage(new ImageIcon(MainClass.class.getResource("/Images/logo.gif")).getImage());
        splitPane.setBackground(new java.awt.Color(255, 255, 255));
        splitPane.setBorder(new javax.swing.border.BevelBorder(javax.swing.border.BevelBorder.RAISED, new java.awt.Color(153, 204, 255), new java.awt.Color(153, 204, 255), new java.awt.Color(153, 204, 255), new java.awt.Color(153, 204, 255)));
        splitPane.setDividerLocation(450);
        splitPane.setDividerSize(10);
        original_panel.setLayout(new java.awt.BorderLayout());

        original_panel.setBackground(new java.awt.Color(255, 255, 255));
        original_panel.setBorder(new javax.swing.border.LineBorder(new java.awt.Color(153, 204, 255), 2));
        original_panel.setPreferredSize(new java.awt.Dimension(450, 430));
        splitPane.setLeftComponent(original_panel);

        caricature_panel.setLayout(new java.awt.BorderLayout());

        caricature_panel.setBackground(new java.awt.Color(255, 255, 255));
        caricature_panel.setBorder(new javax.swing.border.LineBorder(new java.awt.Color(153, 204, 255), 2));
        caricature_panel.setPreferredSize(new java.awt.Dimension(450, 430));
        splitPane.setRightComponent(caricature_panel);

        getContentPane().add(splitPane, java.awt.BorderLayout.CENTER);

        bottomPanel.setLayout(null);

        bottomPanel.setBackground(new java.awt.Color(255, 255, 255));
        bottomPanel.setPreferredSize(new java.awt.Dimension(10, 50));
        original.setFont(new java.awt.Font("Verdana", 1, 18));
        original.setText("Original");
        original.setBackground(new java.awt.Color(255, 255, 255));
        original.setBorder(new javax.swing.border.LineBorder(new java.awt.Color(153, 204, 255), 2));
        bottomPanel.add(original);
        original.setBounds(170, 0, 84, 27);

        ready.setFont(new java.awt.Font("Arial Black", 1, 14));
        ready.setText("Ready!");
        ready.setBackground(new java.awt.Color(153, 204, 255));
        ready.setBorder(new javax.swing.border.CompoundBorder(new javax.swing.border.EtchedBorder(new java.awt.Color(153, 204, 255), new java.awt.Color(153, 204, 255)), new javax.swing.border.SoftBevelBorder(javax.swing.border.BevelBorder.RAISED)));
        bottomPanel.add(ready);
        ready.setBounds(460, 0, 100, 40);
        ready.addActionListener(this);
        ready.setEnabled(false);

        caricature.setFont(new java.awt.Font("Verdana", 1, 18));
        caricature.setText("Caricature");
        caricature.setBackground(new java.awt.Color(255, 255, 255));
        caricature.setBorder(new javax.swing.border.LineBorder(new java.awt.Color(153, 204, 255), 2));
        bottomPanel.add(caricature);
        caricature.setBounds(640, 0, 109, 27);

        reset.setFont(new java.awt.Font("Arial Black", 1, 14));
        reset.setText("Reset");
        reset.setBackground(new java.awt.Color(153, 204, 255));
        reset.setBorder(new javax.swing.border.CompoundBorder(new javax.swing.border.EtchedBorder(), new javax.swing.border.SoftBevelBorder(javax.swing.border.BevelBorder.RAISED)));
        bottomPanel.add(reset);
        reset.setBounds(340, 0, 100, 40);    
        reset.addActionListener(this);
        reset.setEnabled(false);
        
        
        getContentPane().add(bottomPanel, java.awt.BorderLayout.SOUTH);
        
        topPanel.setLayout(null);

        topPanel.setBackground(new java.awt.Color(255, 255, 255));
        topPanel.setBorder(new javax.swing.border.LineBorder(new java.awt.Color(153, 204, 255), 3));
        topPanel.setPreferredSize(new java.awt.Dimension(10, 100));
        noiseBtn.setIcon(new javax.swing.ImageIcon(getClass().getResource("/Images/rubber.gif")));
        noiseBtn.setBackground(new java.awt.Color(153, 204, 255));
        noiseBtn.setToolTipText("Remove Noise");
        noiseBtn.setBorder(new javax.swing.border.CompoundBorder(new javax.swing.border.EtchedBorder(), new javax.swing.border.SoftBevelBorder(javax.swing.border.BevelBorder.RAISED)));
        topPanel.add(noiseBtn);
        noiseBtn.setBounds(130, 30, 30, 30);
        noiseBtn.setToolTipText("Reduce Noise");
        noiseBtn.addActionListener(this);
        noiseBtn.setEnabled(false);

        slider.setFont(new java.awt.Font("MS Sans Serif", 0, 11));
        slider.setPaintLabels(true);
        slider.setPaintTicks(true);
        slider.setMinorTickSpacing(1);
        slider.setMajorTickSpacing(5);
        slider.setBackground(new java.awt.Color(255, 255, 255));
        slider.setToolTipText("Remove Noise");
        slider.setMaximum(25);
        slider.setSnapToTicks(true);
        slider.setBorder(new javax.swing.border.LineBorder(new java.awt.Color(153, 204, 255), 3));
        slider.setOpaque(false);
        topPanel.add(slider);
        slider.setBounds(160, 20, 200, 50);
        slider.setVisible(false);
        slider.addChangeListener(this);

        automaticBtn.setFont(new java.awt.Font("Verdana", 1, 12));
        automaticBtn.setText("Automatic");
        automaticBtn.setOpaque(false);
        topPanel.add(automaticBtn);
        automaticBtn.setBounds(360, 30, 110, 25);
        automaticBtn.setToolTipText("Add points to caricature");
        group.add(automaticBtn);
        automaticBtn.setSelected(true);
        
        
        manualBtn.setFont(new java.awt.Font("Verdana", 1, 12));
        manualBtn.setText("Manual");
        manualBtn.setToolTipText("Caricature the image yourself!");
        manualBtn.setOpaque(false);
        topPanel.add(manualBtn);
        manualBtn.setBounds(360, 50, 73, 25);
        group.add(manualBtn);
        
        openBtn.setIcon(new javax.swing.ImageIcon(getClass().getResource("/Images/open.gif")));
        openBtn.setBackground(new java.awt.Color(153, 204, 255));
        openBtn.setBorder(new javax.swing.border.CompoundBorder(new javax.swing.border.EtchedBorder(), new javax.swing.border.SoftBevelBorder(javax.swing.border.BevelBorder.RAISED)));
        openBtn.setToolTipText("Open");
        topPanel.add(openBtn);
        openBtn.setBounds(10, 30, 30, 30);
        openBtn.addActionListener(this);

        iconLabel.setIcon(new javax.swing.ImageIcon(getClass().getResource("/Images/logo2.jpg")));
        topPanel.add(iconLabel);
        iconLabel.setBounds(820, 10, 70, 70);

        select.setFont(new java.awt.Font("Verdana", 1, 14));
        select.setText("Please select the ");
        topPanel.add(select);
        select.setBounds(460, 40, 140, 20);
        select.setVisible(false);
        
        extra.setFont(new java.awt.Font("Verdana", 1, 10));
        extra.setText("Or take the measurement of another face (Head length first)");
        topPanel.add(extra);
        extra.setBounds(460, 60, 540, 20);
        extra.setVisible(false);


        shown.setFont(new java.awt.Font("Verdana", 1, 14));
        shown.setText("as Shown");
        topPanel.add(shown);
        shown.setBounds(730, 40, 80, 20);
        shown.setVisible(false);

        label.setFont(new java.awt.Font("Verdana", 1, 14));
        label.setText(str[count]);
        label.setForeground(new java.awt.Color(153, 204, 255));
        topPanel.add(label);
        label.setBounds(610, 40, 110, 20);
        label.setVisible(false);

        undo.setIcon(new javax.swing.ImageIcon(getClass().getResource("/Images/undo.gif")));
        undo.setBackground(new java.awt.Color(153, 204, 255));
        undo.setBorder(new javax.swing.border.CompoundBorder(new javax.swing.border.EtchedBorder(), new javax.swing.border.SoftBevelBorder(javax.swing.border.BevelBorder.RAISED)));
        topPanel.add(undo);
        undo.setBounds(50, 30, 30, 30);
        undo.setEnabled(false);
        undo.addActionListener(this);
        undo.setToolTipText("Undo");

        border.setBorder(new javax.swing.border.TitledBorder(new LineBorder(Color.red,4),"Measurments",TitledBorder.LEFT,TitledBorder.DEFAULT_POSITION, new java.awt.Font("Verdana", 1, 12), new java.awt.Color(153, 204, 255)));
        topPanel.add(border);
        border.setBounds(450, 0, 450, 90);
        border.setVisible(false);

        text.setFont(new java.awt.Font("Arial Black", 0, 14));
        text.setText("T");
        text.setBackground(new java.awt.Color(153, 204, 255));
        text.setBorder(new javax.swing.border.CompoundBorder(new javax.swing.border.EtchedBorder(), new javax.swing.border.SoftBevelBorder(javax.swing.border.BevelBorder.RAISED)));
        topPanel.add(text);
        text.setBounds(90, 30, 30, 30);
        text.setEnabled(false);
        text.addActionListener(this);
        text.setToolTipText("Add caption");
       
        getContentPane().add(topPanel, java.awt.BorderLayout.NORTH);
       

        fileMenu.setText("File");
        fileMenu.setBackground(new java.awt.Color(255, 255, 255));
        fileMenu.setFont(new java.awt.Font("Verdana", 1, 12));
        fileMenu.setMnemonic('F');
        Open.setText("Open");
        Open.setMnemonic('O');
        Open.addActionListener(this);
        Open.setBackground(new java.awt.Color(153, 204, 255));
        fileMenu.add(Open);

        fileMenu.add(jSeparator1);

        saveJpg.setText("SaveAsJPEG");
        saveJpg.setMnemonic('J');
        saveJpg.setBackground(new java.awt.Color(153, 204, 255));
        saveJpg.addActionListener(this);
        saveJpg.setEnabled(false);
        fileMenu.add(saveJpg);

        saveAsXML.setText("SaveAsXML");
        saveAsXML.setBackground(new java.awt.Color(153, 204, 255));
        saveAsXML.setMnemonic('X');
        saveAsXML.addActionListener(this);
        saveAsXML.setEnabled(false);
        
        fileMenu.add(saveAsXML);

        fileMenu.add(jSeparator2);

        print.setText("Print");
        print.setBackground(new java.awt.Color(153, 204, 255));
        print.setMnemonic('P');
        print.addActionListener(this);
        print.setEnabled(false);
        fileMenu.add(print);

        fileMenu.add(jSeparator3);

        exit.setText("Exit");
        exit.setBackground(new java.awt.Color(153, 204, 255));
        exit.setMnemonic('E');
        exit.addActionListener(this);
        fileMenu.add(exit);

        MenuBar.add(fileMenu);

        modeMenu.setText("Mode");
        modeMenu.setBackground(new java.awt.Color(255, 255, 255));
        modeMenu.setMnemonic('M');
        modeMenu.setFont(new java.awt.Font("Verdana", 1, 12));
        automatic.setText("Automatic");
        automatic.setMnemonic('A');
        automatic.setBackground(new java.awt.Color(153, 204, 255));
        group1.add(automatic);
        automatic.setSelected(true);          
        modeMenu.add(automatic);

        manual.setText("Manual");
        manual.setBackground(new java.awt.Color(153, 204, 255));
        manual.setMnemonic('M');
        group1.add(manual);
        modeMenu.add(manual);
        
        MenuBar.add(modeMenu);
        MenuBar.setBackground(new java.awt.Color(255, 255, 255));

        help.setText("Help");
        help.setMnemonic('H');
        help.setFont(new java.awt.Font("Verdana", 1, 12));
        help.setBackground(new java.awt.Color(255, 255, 255));   
        help.add(Index);
        Index.setMnemonic('I');
        Index.setBackground(new java.awt.Color(153, 204, 255));
        Index.addActionListener(this);
        
        help.add(online);
        online.setMnemonic('O');
        online.setBackground(new java.awt.Color(153, 204, 255));
        online.addActionListener(this);
        
        MenuBar.add(help);        
        setJMenuBar(MenuBar);
        
        automaticBtn.addActionListener(this);                
        manualBtn.addActionListener(this);
        automatic.addActionListener(this);                
        manual.addActionListener(this);        
        pack();
        centre();    
    }
    
    /** Exit the Application */
    private void exitForm(java.awt.event.WindowEvent evt) {
        System.exit(0);
    }
    
    /**
     * @param args the command line arguments
     */
    public static void main(String args[]) {
        try {
         UIManager.setLookAndFeel("org.fife.plaf.Office2003.Office2003LookAndFeel");
        // UIManager.setLookAndFeel("org.fife.plaf.OfficeXP.OfficeXPLookAndFeel");
      } catch (Exception e) {
         System.err.println("Oops!  Something went wrong!");
      }
        new MainClass().show();
    }
    
    
    public void actionPerformed(ActionEvent e) {
    
        if(e.getSource()==Open||e.getSource()==openBtn){
            JFileChooser jfc = new JFileChooser(path);
            int returnVal = jfc.showOpenDialog(this);
            path = jfc.getCurrentDirectory();
            if (returnVal == JFileChooser.APPROVE_OPTION) {
                fil = jfc.getSelectedFile();   
                //check if the image can be read
                String s = fil.getName().substring(fil.getName().lastIndexOf('.')+1);
                if(canReadExtension(s)){
                    try{    
                        if(car!=null){
                            car.removeList();
                            car=null;
                        }
                        //this will create a new panel with your phtograph drawn on it
                        car = new Panels(this,fil,original_panel.getWidth(),original_panel.getHeight());
                        while(!car.done()){}                   
                        splitPane.remove(original_panel);  
                        splitPane.setLeftComponent(car); 
                        splitPane.setDividerLocation(450);      
                        this.repaint();
                        this.validate();
                        ready.setEnabled(true);
                        reset.setEnabled(true);
                    }catch(Exception et){et.printStackTrace();}
                    
                    //bringing up the helper at the top ofthe toolbar only if the automtic option is selected
                    if(automaticBtn.isSelected()||automatic.isSelected()){
                        count=0;
                        select.setText("Please select the ");
                        shown.setVisible(true);
                        extra.setVisible(false);
                        border.setVisible(true);
                        select.setVisible(true);
                        label.setVisible(true);
                        iconLabel.setVisible(true);
                        iconLabel.setIcon(new javax.swing.ImageIcon(getClass().getResource("/Images/"+count+".JPG")));
                        label.setText(str[count]);
                    }
                }
                else{
                    JOptionPane.showMessageDialog(this,"You can only open files with extention .jpg, .gif or .png");
                }
            }
            else {}    
        }        
        
        //allows you to save your image as JPG only when it caricatured
        else if(e.getSource()==saveJpg){
            try{
                JFileChooser Saver = new JFileChooser();
                int returnval = Saver. showSaveDialog(MainClass.this);
                if(returnval == JFileChooser.APPROVE_OPTION){
                    java.io.File filesave = Saver.getSelectedFile();
                    String curDir = Saver.getCurrentDirectory().toString();
                    String filename = curDir+"/"+filesave.getName()+ ".jpg";
                    new save(pans,filename);
                }
            }catch(Exception g) {g.printStackTrace();}
        }
        
        //allows you to print your caricatures.
        else if(e.getSource()==print){
            PrintContentPanel pr = new PrintContentPanel(pans,job,pf2);
        }
                
        else if(e.getSource()==exit){
            System.exit(0);
        }       
        
        //creates a new panel with your caricatured picture
        else if(e.getSource()==ready){  
            if(car!=null){
                int x=0;
                increment=14;
                if(car.getPoints().size()==0)init=true;
                if(car.getPoints().size()>0 &&car.getPoints().size()<13)
                    init=false;
                while(x<car.getPoints().size()){
                    if(car.getPoints().size()==increment)    
                        init=true;
                    x=increment;
                    increment=increment+14;
                }
                if(!init){
                    JOptionPane.showMessageDialog(this,"You did not draw all the lines. Start again!");
                    car.setPoints();
                    count=0;
                    iconLabel.setIcon(new javax.swing.ImageIcon(getClass().getResource("/Images/"+count+".JPG")));
                    label.setText(str[count]);
                    
                }
                else{

                    car.caricaturePoints();
                    if(pans!=null){     
                        pans=null;
                        System.gc();
                    }
                    while(pans!=null){}
                    pans = new Cartoon(this,car.getImage(),car.getBrightnessArray());            
                    splitPane.remove(caricature_panel);                
                    splitPane.setRightComponent(pans);
                    splitPane.setDividerLocation(445);
                    repaint();
                    pans.revalidate();
                    splitPane.repaint();
                    print.setEnabled(true);
                    saveAsXML.setEnabled(true);
                    saveJpg.setEnabled(true);
                    noiseBtn.setEnabled(true);
                    text.setEnabled(true);
                    car.setPoints();                   
                }
            }
        }
        //When you have selected a pixels distance and clicked ok you can give the file a name
        else if(e.getActionCommand().equals("ok")){
            JFileChooser Saver = new JFileChooser();
            int returnval = Saver. showSaveDialog(MainClass.this);
            if(returnval == JFileChooser.APPROVE_OPTION){
                java.io.File filesave = Saver.getSelectedFile();
                String curDir = Saver.getCurrentDirectory().toString();                   
                String filename = curDir+"/"+filesave.getName()+ ".xml";                   
                if(xml!=null){
                    xml=null;
                    System.gc();
                }                    
                xml= new XML(filename, pans.getImage(), selection.getResult());
                selection.dispose();
                selection=null;
            }
        }
        
        else if(e.getSource()==saveAsXML){
            if(selection==null)                
                selection = new Selected(this,true);
            selection.show();              
        }
        
        else if(e.getSource()==automaticBtn||e.getSource()==automatic){
            automaticBtn.setSelected(true);
            automatic.setSelected(true);
            if(car!=null){
                count=0;
                select.setText("Please select the ");            
                shown.setVisible(true);
                extra.setVisible(false);
                border.setVisible(true);
                select.setVisible(true);
                label.setVisible(true);
                iconLabel.setVisible(true);
                iconLabel.setIcon(new javax.swing.ImageIcon(getClass().getResource("/Images/"+count+".JPG")));
                label.setText(str[count]);
            }
        }
        
        else if(e.getSource()==manualBtn||e.getSource()==manual){ 
            manual.setSelected(true);
            manualBtn.setSelected(true);
            if(car!=null)
                car.setPoints();
            shown.setVisible(false);            
            extra.setVisible(false);
            border.setVisible(false);
            select.setVisible(false);
            label.setVisible(false);
            iconLabel.setIcon(new javax.swing.ImageIcon(getClass().getResource("/Images/logo2.jpg")));
            count=0;        
        }
        
        else if(e.getSource()==noiseBtn){
            if(noiseBtn.isSelected())
                slider.setVisible(true);           
            else
                slider.setVisible(false);
        }
        
        else if (e.getSource()==online){
            BrowserControl.displayURL("http://www.dcs.qmul.ac.uk/sodarace");
        }
        
        else if (e.getSource()==Index){
            new HelpSystem();
        }
        
        else if(e.getSource()==undo){
            if(automatic.isSelected()){
                if(car.getPoints().size()!=0){
                    car.removeLast();
                    if(count>0)       
                        count--;
                    else if(count==0)
                        count=6;
                    if(count>=0 && count<7){
                        iconLabel.setIcon(new javax.swing.ImageIcon(getClass().getResource("/Images/"+count+".JPG")));               
                        label.setText(str[count]);
                    }
                }
            }
        }
        else if(e.getSource()==reset){            
            if(car!=null){
                car.removeList();
                car=null;
            }
            //this will create a new panel with your phtograph drawn on it
            car = new Panels(this,fil,original_panel.getWidth(),original_panel.getHeight());
            while(!car.done()){}                   
            splitPane.remove(original_panel);  
            splitPane.setLeftComponent(car); 
            splitPane.setDividerLocation(450);      
            this.repaint();
            this.validate();
            
            if(automaticBtn.isSelected()||automatic.isSelected()){
                count=0;
                select.setText("Please select the ");
                shown.setVisible(true);
                extra.setVisible(false);
                border.setVisible(true);
                select.setVisible(true);
                label.setVisible(true);
                iconLabel.setVisible(true);
                iconLabel.setIcon(new javax.swing.ImageIcon(getClass().getResource("/Images/"+count+".JPG")));
                label.setText(str[count]);
            }
        }
    }
    //returns boolean if the Text button is selected
    public boolean getButtonState(){
        if(text.isSelected())
            return true;
        else 
            return false;
}
    
    public boolean getAutotmatic(){
        if(automaticBtn.isSelected())
            return true;
        else 
            return false;
    }
    
    public void setEnable(){
        undo.setEnabled(true);
        count++;
        if(count<7 ){
            select.setText("Please select the");
            shown.setVisible(true);
            label.setVisible(true);
            extra.setVisible(false);
            iconLabel.setIcon(new javax.swing.ImageIcon(getClass().getResource("/Images/"+count+".JPG")));
            label.setText(str[count]);
        }
        
        else{            
            select.setBounds(460, 40, 400, 20);
            iconLabel.setIcon(new javax.swing.ImageIcon(getClass().getResource("/Images/logo2.jpg")));
            select.setText("That's it! Done! Click the Ready Button");
            extra.setVisible(true);
            shown.setVisible(false);
            label.setVisible(false);
            count=0;
        }            
    }
    
    //puts the application in the centre of the screen
    public void centre() {        
        Dimension screenSize = Toolkit.getDefaultToolkit().getScreenSize();
        Dimension frameSize = getSize();
        int half= frameSize.width/2;
        int half2= frameSize.height/2;
        setLocation((screenSize.width/2) -half , (screenSize.height/2) - half2);
    }
    
    //checks if the image we'return trying to open can be read
    public boolean canReadExtension(String fileExt) {
        Iterator iter = ImageIO.getImageReadersBySuffix(fileExt);
        return iter.hasNext();
    }  
    
    private void ShowSplashScreen(JFrame frame){
        MediaTracker mt = new MediaTracker(frame);
        Image splashIm = Toolkit.getDefaultToolkit().getImage((MainClass.class).getClassLoader().getSystemResource("splash.jpg"));
        mt.addImage(splashIm,0);
        try{
            mt.waitForID(0);        
        }
        catch(InterruptedException interruptedexception) { }
        SplashScreen sw = new SplashScreen(frame, splashIm);        
        try{
            Thread.sleep(1500L);          
        }
        catch(InterruptedException interruptedexception1) { }
        sw.dispose();
    }
  
       
    public void stateChanged(ChangeEvent e) {
        if(pans!=null){
            pans.setRemoveNoise(slider.getValue());
            pans.repaint();
            pans.validate();
            this.repaint();
            this.validate();
        }
    }
   
    
    // Variables declaration - do not modify
    private javax.swing.JMenuBar MenuBar;
    private javax.swing.JMenuItem Open;
    private javax.swing.JRadioButtonMenuItem automatic;
    private javax.swing.JRadioButton automaticBtn;
    private javax.swing.JPanel bottomPanel;
    private javax.swing.JLabel caricature;
    private javax.swing.JPanel caricature_panel;
    private javax.swing.JMenuItem exit;
    private javax.swing.JMenu fileMenu;
    private javax.swing.ButtonGroup group;
    private javax.swing.ButtonGroup group1;
    private javax.swing.JSeparator jSeparator1;
    private javax.swing.JSeparator jSeparator2;
    private javax.swing.JSeparator jSeparator3;
    private javax.swing.JSeparator jSeparator4;    
    private javax.swing.JRadioButtonMenuItem manual;
    private javax.swing.JRadioButton manualBtn;
    private javax.swing.JMenu modeMenu;
    private javax.swing.JLabel original;
    private javax.swing.JPanel original_panel;
    private javax.swing.JMenuItem print;
    private javax.swing.JButton ready;
    private javax.swing.JButton reset;    
    private javax.swing.JMenuItem saveAsXML;
    private javax.swing.JMenuItem saveJpg;
    private javax.swing.JSplitPane splitPane;
    private javax.swing.JPanel topPanel;
    private javax.swing.JCheckBoxMenuItem measure;    
    private javax.swing.JMenu option;
    private javax.swing.JMenu help;
    private File path=null;
    private File fil;
    private Cartoon pans;
    private Panels car;
    PrinterJob job = PrinterJob.getPrinterJob();
    PageFormat pf2 = new PageFormat();
    public boolean guide= false;
    private javax.swing.JSlider slider;
    private javax.swing.JToggleButton noiseBtn;
    JButton openBtn;
    XML xml;
    JMenuItem Index= new JMenuItem("Index");
    JMenuItem online= new JMenuItem("Online");
    String str[]= {"Head Length","Head Width", "Left Eye", "Right Eye","Nose Width", "Mouth Width", "Cheek Width" };
    public int count=0;
    private javax.swing.JLabel select;
    private javax.swing.JLabel shown;
    private javax.swing.JButton undo;
    private javax.swing.JLabel iconLabel;
    private javax.swing.JLabel label;
    private javax.swing.JLabel border;    
    JToggleButton text= new JToggleButton();
    Selected selection;    
    int increment=14;
    boolean init=false;
    JLabel extra = new JLabel();
}

)