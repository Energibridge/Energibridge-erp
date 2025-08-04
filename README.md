<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Energibridge ERP System</title>
    <script src="https://unpkg.com/react@18/umd/react.development.js"></script>
    <script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script src="https://unpkg.com/lucide-react@latest/dist/umd/lucide-react.js"></script>
    <script src="https://cdn.tailwindcss.com"></script>
</head>
<body>
    <div id="root"></div>
    
    <script type="text/babel">
        const { useState, useEffect } = React;
        const { Plus, Search, Edit, Trash2, Send, FileText, Package, DollarSign, Users, Download, Mail } = lucide;

        const EnergibrideERP = () => {
          const [currentView, setCurrentView] = useState('dashboard');
          const [customers, setCustomers] = useState([
            {
              id: 1,
              name: 'Dragon Oil Turkmenistan Limited',
              address: '9th km Hazar Balkanabat high road, Hazar Balkanabat Region, 745030, Turkmenistan',
              telephone: '99312366391',
              email: 'procurement@dragonoil.tm',
              reference: 'NI'
            }
          ]);
          
          const [inquiries, setInquiries] = useState([
            {
              id: 1,
              customerId: 1,
              date: '2025-01-15',
              items: [
                { description: 'Industrial Equipment Part A', qty: 12, estimatedPrice: 25.00 },
                { description: 'Technical Component B', qty: 8, estimatedPrice: 45.00 }
              ],
              status: 'pending',
              notes: 'Urgent requirement for Q1 operations'
            }
          ]);
          
          const [quotations, setQuotations] = useState([]);
          const [orders, setOrders] = useState([]);
          const [invoices, setInvoices] = useState([]);
          
          const [showQuotationForm, setShowQuotationForm] = useState(false);
          const [showCustomerForm, setShowCustomerForm] = useState(false);
          const [selectedInquiry, setSelectedInquiry] = useState(null);
          const [quotationItems, setQuotationItems] = useState([]);

          // Generate quotation number
          const generateQuotationNumber = () => {
            return `EB-${Date.now().toString().slice(-6)}`;
          };

          // Create quotation from inquiry
          const createQuotationFromInquiry = (inquiry) => {
            const customer = customers.find(c => c.id === inquiry.customerId);
            setSelectedInquiry(inquiry);
            setQuotationItems(inquiry.items.map(item => ({
              ...item,
              unitPrice: item.estimatedPrice,
              total: item.qty * item.estimatedPrice,
              leadTime: '7-10 Days'
            })));
            setShowQuotationForm(true);
          };

          // Save quotation
          const saveQuotation = () => {
            const customer = customers.find(c => c.id === selectedInquiry.customerId);
            const totalQuantity = quotationItems.reduce((sum, item) => sum + item.qty, 0);
            const totalAmount = quotationItems.reduce((sum, item) => sum + item.total, 0);
            
            const newQuotation = {
              id: quotations.length + 1,
              quotationNo: generateQuotationNumber(),
              date: new Date().toISOString().split('T')[0],
              customer: customer,
              items: quotationItems,
              totalQuantity,
              totalAmount,
              grandTotal: totalAmount,
              status: 'sent',
              terms: {
                validity: '30 days from the date of quotation',
                payment: 'Net 30 Days payment after invoice submission',
                delivery: 'DDP JAFZA',
                sale: 'Strictly subject to prior sale'
              }
            };
            
            setQuotations([...quotations, newQuotation]);
            
            // Update inquiry status
            setInquiries(inquiries.map(inq => 
              inq.id === selectedInquiry.id ? { ...inq, status: 'quoted' } : inq
            ));
            
            setShowQuotationForm(false);
            setSelectedInquiry(null);
            setQuotationItems([]);
            alert('Quotation created and sent successfully!');
          };

          // Add new customer
          const addCustomer = (customerData) => {
            const newCustomer = {
              id: customers.length + 1,
              ...customerData
            };
            setCustomers([...customers, newCustomer]);
            setShowCustomerForm(false);
          };

          // Dashboard stats
          const stats = {
            totalInquiries: inquiries.length,
            pendingQuotations: quotations.filter(q => q.status === 'sent').length,
            confirmedOrders: orders.length,
            totalRevenue: invoices.reduce((sum, inv) => sum + inv.amount, 0)
          };

          const QuotationPreview = ({ quotation }) => (
            <div className="bg-white p-8 border border-gray-300 max-w-4xl mx-auto" style={{ fontFamily: 'Arial, sans-serif' }}>
              {/* Header */}
              <div className="flex justify-between items-start mb-6">
                <div className="flex items-center">
                  <div className="w-16 h-16 bg-blue-600 flex items-center justify-center text-white font-bold text-xl mr-4">
                    EB
                  </div>
                  <div>
                    <h1 className="text-xl font-bold text-blue-600">ENERGIBRIDGE</h1>
                  </div>
                </div>
                <div className="text-right text-sm">
                  <div className="font-bold">ENERGIBRIDGE TRADING LLC</div>
                  <div>API Trio Office Tower, 3404, SZR,</div>
                  <div>Dubai, UAE</div>
                  <div>Email: info@energibridge.com</div>
                  <div>Number: +971-4-574-951</div>
                </div>
              </div>

              <div className="text-center mb-6">
                <h2 className="text-lg font-bold underline">COMMERCIAL/TECHNICAL QUOTATION</h2>
              </div>

              {/* Customer and Quotation Details */}
              <div className="grid grid-cols-2 gap-4 mb-6 text-sm">
                <div>
                  <div className="mb-2"><strong>CUSTOMER NAME:</strong> {quotation.customer.name}</div>
                  <div className="mb-2"><strong>ADDRESS:</strong> {quotation.customer.address}</div>
                  <div className="mb-2"><strong>TELEPHONE NO:</strong> {quotation.customer.telephone}</div>
                </div>
                <div>
                  <div className="mb-2"><strong>QUOTATION NO:</strong> {quotation.quotationNo}</div>
                  <div className="mb-2"><strong>QUOTATION DATE:</strong> {quotation.date}</div>
                  <div className="mb-2"><strong>CLIENT REFERENCE:</strong> {quotation.customer.reference}</div>
                </div>
              </div>

              <div className="mb-4 text-sm">
                <p>Dear Sir/Madam</p>
                <p>This is in response to your request for quotation sent to us. We would like to quote our best prices, Terms and Delivery for the requested items.</p>
              </div>

              {/* Items Table */}
              <table className="w-full border-collapse border border-gray-400 mb-4 text-sm">
                <thead>
                  <tr className="bg-gray-100">
                    <th className="border border-gray-400 p-2">SL NO</th>
                    <th className="border border-gray-400 p-2">DESCRIPTION</th>
                    <th className="border border-gray-400 p-2">QTY</th>
                    <th className="border border-gray-400 p-2">UNIT PRICE</th>
                    <th className="border border-gray-400 p-2">TOTAL</th>
                    <th className="border border-gray-400 p-2">LEAD TIME</th>
                  </tr>
                </thead>
                <tbody>
                  {quotation.items.map((item, index) => (
                    <tr key={index}>
                      <td className="border border-gray-400 p-2 text-center">{index + 1}</td>
                      <td className="border border-gray-400 p-2">{item.description}</td>
                      <td className="border border-gray-400 p-2 text-center">{item.qty}</td>
                      <td className="border border-gray-400 p-2 text-center">{item.unitPrice.toFixed(2)}</td>
                      <td className="border border-gray-400 p-2 text-center">{item.total.toFixed(2)}</td>
                      <td className="border border-gray-400 p-2 text-center">{item.leadTime}</td>
                    </tr>
                  ))}
                  <tr>
                    <td colSpan="2" className="border border-gray-400 p-2 text-center font-bold">TOTAL QUANTITY</td>
                    <td className="border border-gray-400 p-2 text-center font-bold">{quotation.totalQuantity} PCS</td>
                    <td className="border border-gray-400 p-2 text-center font-bold">TOTAL AMOUNT (AED)</td>
                    <td className="border border-gray-400 p-2 text-center font-bold">AED {quotation.totalAmount.toFixed(2)}</td>
                    <td className="border border-gray-400 p-2"></td>
                  </tr>
                </tbody>
              </table>

              <div className="mb-4 text-sm">
                <strong>Grand Total: Three Hundred Dirhams only.</strong>
              </div>

              <div className="mb-4 text-sm">
                <div className="font-bold">GRAND TOTAL (AED): AED {quotation.grandTotal.toFixed(2)}</div>
              </div>

              {/* Terms and Conditions */}
              <div className="grid grid-cols-2 gap-4 text-sm">
                <div>
                  <h3 className="font-bold bg-gray-100 p-2">TERMS & CONDITIONS</h3>
                  <ul className="list-disc list-inside space-y-1 p-2">
                    <li><strong>Quotation Validity:</strong> {quotation.terms.validity}</li>
                    <li><strong>Payment terms:</strong> {quotation.terms.payment}</li>
                    <li><strong>Delivery terms:</strong> {quotation.terms.delivery}</li>
                    <li><strong>{quotation.terms.sale}</strong></li>
                  </ul>
                </div>
                <div>
                  <h3 className="font-bold bg-gray-100 p-2">REGARDS</h3>
                  <div className="p-2">
                    <div className="font-bold">ADARSH KC</div>
                    <div>97150967031</div>
                  </div>
                </div>
              </div>
            </div>
          );

          return (
            <div className="min-h-screen bg-gray-50">
              {/* Navigation */}
              <nav className="bg-blue-600 text-white p-4">
                <div className="flex items-center justify-between">
                  <div className="flex items-center space-x-2">
                    <div className="w-8 h-8 bg-white text-blue-600 flex items-center justify-center font-bold">
                      EB
                    </div>
                    <h1 className="text-xl font-bold">Energibridge ERP</h1>
                  </div>
                  <div className="flex space-x-4">
                    <button
                      onClick={() => setCurrentView('dashboard')}
                      className={`px-4 py-2 rounded ${currentView === 'dashboard' ? 'bg-blue-800' : 'hover:bg-blue-700'}`}
                    >
                      Dashboard
                    </button>
                    <button
                      onClick={() => setCurrentView('inquiries')}
                      className={`px-4 py-2 rounded ${currentView === 'inquiries' ? 'bg-blue-800' : 'hover:bg-blue-700'}`}
                    >
                      Inquiries
                    </button>
                    <button
                      onClick={() => setCurrentView('quotations')}
                      className={`px-4 py-2 rounded ${currentView === 'quotations' ? 'bg-blue-800' : 'hover:bg-blue-700'}`}
                    >
                      Quotations
                    </button>
                    <button
                      onClick={() => setCurrentView('customers')}
                      className={`px-4 py-2 rounded ${currentView === 'customers' ? 'bg-blue-800' : 'hover:bg-blue-700'}`}
                    >
                      Customers
                    </button>
                  </div>
                </div>
              </nav>

              <div className="p-6">
                {/* Dashboard View */}
                {currentView === 'dashboard' && (
                  <div>
                    <h2 className="text-2xl font-bold mb-6">Dashboard</h2>
                    <div className="grid grid-cols-1 md:grid-cols-4 gap-6 mb-8">
                      <div className="bg-white p-6 rounded-lg shadow">
                        <div className="flex items-center">
                          <FileText className="h-8 w-8 text-blue-600" />
                          <div className="ml-4">
                            <p className="text-2xl font-bold">{stats.totalInquiries}</p>
                            <p className="text-gray-600">Total Inquiries</p>
                          </div>
                        </div>
                      </div>
                      <div className="bg-white p-6 rounded-lg shadow">
                        <div className="flex items-center">
                          <Package className="h-8 w-8 text-green-600" />
                          <div className="ml-4">
                            <p className="text-2xl font-bold">{stats.pendingQuotations}</p>
                            <p className="text-gray-600">Pending Quotations</p>
                          </div>
                        </div>
                      </div>
                      <div className="bg-white p-6 rounded-lg shadow">
                        <div className="flex items-center">
                          <Users className="h-8 w-8 text-purple-600" />
                          <div className="ml-4">
                            <p className="text-2xl font-bold">{customers.length}</p>
                            <p className="text-gray-600">Total Customers</p>
                          </div>
                        </div>
                      </div>
                      <div className="bg-white p-6 rounded-lg shadow">
                        <div className="flex items-center">
                          <DollarSign className="h-8 w-8 text-yellow-600" />
                          <div className="ml-4">
                            <p className="text-2xl font-bold">AED {stats.totalRevenue}</p>
                            <p className="text-gray-600">Total Revenue</p>
                          </div>
                        </div>
                      </div>
                    </div>

                    {/* Recent Activities */}
                    <div className="bg-white rounded-lg shadow p-6">
                      <h3 className="text-lg font-semibold mb-4">Recent Activities</h3>
                      <div className="space-y-3">
                        {inquiries.slice(0, 5).map(inquiry => {
                          const customer = customers.find(c => c.id === inquiry.customerId);
                          return (
                            <div key={inquiry.id} className="flex items-center justify-between p-3 bg-gray-50 rounded">
                              <div>
                                <p className="font-medium">New inquiry from {customer?.name}</p>
                                <p className="text-sm text-gray-600">{inquiry.date}</p>
                              </div>
                              <span className={`px-2 py-1 rounded text-xs font-medium ${
                                inquiry.status === 'pending' ? 'bg-yellow-100 text-yellow-800' : 'bg-green-100 text-green-800'
                              }`}>
                                {inquiry.status}
                              </span>
                            </div>
                          );
                        })}
                      </div>
                    </div>
                  </div>
                )}

                {/* Inquiries View */}
                {currentView === 'inquiries' && (
                  <div>
                    <div className="flex justify-between items-center mb-6">
                      <h2 className="text-2xl font-bold">Customer Inquiries</h2>
                    </div>
                    <div className="bg-white rounded-lg shadow overflow-hidden">
                      <table className="min-w-full">
                        <thead className="bg-gray-50">
                          <tr>
                            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                              Customer
                            </th>
                            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                              Date
                            </th>
                            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                              Items
                            </th>
                            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                              Status
                            </th>
                            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                              Actions
                            </th>
                          </tr>
                        </thead>
                        <tbody className="bg-white divide-y divide-gray-200">
                          {inquiries.map(inquiry => {
                            const customer = customers.find(c => c.id === inquiry.customerId);
                            return (
                              <tr key={inquiry.id}>
                                <td className="px-6 py-4 whitespace-nowrap">
                                  <div>
                                    <div className="text-sm font-medium text-gray-900">{customer?.name}</div>
                                    <div className="text-sm text-gray-500">{customer?.email}</div>
                                  </div>
                                </td>
                                <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                                  {inquiry.date}
                                </td>
                                <td className="px-6 py-4 text-sm text-gray-900">
                                  {inquiry.items.length} items
                                </td>
                                <td className="px-6 py-4 whitespace-nowrap">
                                  <span className={`px-2 inline-flex text-xs leading-5 font-semibold rounded-full ${
                                    inquiry.status === 'pending' ? 'bg-yellow-100 text-yellow-800' : 'bg-green-100 text-green-800'
                                  }`}>
                                    {inquiry.status}
                                  </span>
                                </td>
                                <td className="px-6 py-4 whitespace-nowrap text-sm font-medium">
                                  {inquiry.status === 'pending' && (
                                    <button
                                      onClick={() => createQuotationFromInquiry(inquiry)}
                                      className="text-blue-600 hover:text-blue-900 flex items-center"
                                    >
                                      <FileText className="h-4 w-4 mr-1" />
                                      Create Quotation
                                    </button>
                                  )}
                                </td>
                              </tr>
                            );
                          })}
                        </tbody>
                      </table>
                    </div>
                  </div>
                )}

                {/* Quotations View */}
                {currentView === 'quotations' && (
                  <div>
                    <div className="flex justify-between items-center mb-6">
                      <h2 className="text-2xl font-bold">Quotations</h2>
                    </div>
                    <div className="bg-white rounded-lg shadow overflow-hidden">
                      <table className="min-w-full">
                        <thead className="bg-gray-50">
                          <tr>
                            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                              Quotation No
                            </th>
                            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                              Customer
                            </th>
                            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                              Date
                            </th>
                            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                              Amount
                            </th>
                            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                              Status
                            </th>
                            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                              Actions
                            </th>
                          </tr>
                        </thead>
                        <tbody className="bg-white divide-y divide-gray-200">
                          {quotations.map(quotation => (
                            <tr key={quotation.id}>
                              <td className="px-6 py-4 whitespace-nowrap text-sm font-medium text-gray-900">
                                {quotation.quotationNo}
                              </td>
                              <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                                {quotation.customer.name}
                              </td>
                              <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                                {quotation.date}
                              </td>
                              <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                                AED {quotation.totalAmount.toFixed(2)}
                              </td>
                              <td className="px-6 py-4 whitespace-nowrap">
                                <span className="px-2 inline-flex text-xs leading-5 font-semibold rounded-full bg-blue-100 text-blue-800">
                                  {quotation.status}
                                </span>
                              </td>
                              <td className="px-6 py-4 whitespace-nowrap text-sm font-medium">
                                <div className="flex space-x-2">
                                  <button
                                    onClick={() => {
                                      setSelectedInquiry(quotation);
                                      setCurrentView('quotation-preview');
                                    }}
                                    className="text-blue-600 hover:text-blue-900"
                                  >
                                    <FileText className="h-4 w-4" />
                                  </button>
                                  <button className="text-green-600 hover:text-green-900">
                                    <Send className="h-4 w-4" />
                                  </button>
                                  <button className="text-gray-600 hover:text-gray-900">
                                    <Download className="h-4 w-4" />
                                  </button>
                                </div>
                              </td>
                            </tr>
                          ))}
                        </tbody>
                      </table>
                    </div>
                  </div>
                )}

                {/* Customers View */}
                {currentView === 'customers' && (
                  <div>
                    <div className="flex justify-between items-center mb-6">
                      <h2 className="text-2xl font-bold">Customers</h2>
                      <button
                        onClick={() => setShowCustomerForm(true)}
                        className="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700 flex items-center"
                      >
                        <Plus className="h-4 w-4 mr-2" />
                        Add Customer
                      </button>
                    </div>
                    <div className="bg-white rounded-lg shadow overflow-hidden">
                      <table className="min-w-full">
                        <thead className="bg-gray-50">
                          <tr>
                            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                              Name
                            </th>
                            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                              Contact
                            </th>
                            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                              Address
                            </th>
                            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                              Actions
                            </th>
                          </tr>
                        </thead>
                        <tbody className="bg-white divide-y divide-gray-200">
                          {customers.map(customer => (
                            <tr key={customer.id}>
                              <td className="px-6 py-4 whitespace-nowrap">
                                <div className="text-sm font-medium text-gray-900">{customer.name}</div>
                              </td>
                              <td className="px-6 py-4 whitespace-nowrap">
                                <div className="text-sm text-gray-900">{customer.telephone}</div>
                                <div className="text-sm text-gray-500">{customer.email}</div>
                              </td>
                              <td className="px-6 py-4 text-sm text-gray-900">
                                {customer.address}
                              </td>
                              <td className="px-6 py-4 whitespace-nowrap text-sm font-medium">
                                <div className="flex space-x-2">
                                  <button className="text-blue-600 hover:text-blue-900">
                                    <Edit className="h-4 w-4" />
                                  </button>
                                  <button className="text-red-600 hover:text-red-900">
                                    <Trash2 className="h-4 w-4" />
                                  </button>
                                </div>
                              </td>
                            </tr>
                          ))}
                        </tbody>
                      </table>
                    </div>
                  </div>
                )}

                {/* Quotation Preview */}
                {currentView === 'quotation-preview' && selectedInquiry && (
                  <div>
                    <div className="flex justify-between items-center mb-6">
                      <button
                        onClick={() => setCurrentView('quotations')}
                        className="text-blue-600 hover:text-blue-800"
                      >
                        ← Back to Quotations
                      </button>
                      <div className="flex space-x-2">
                        <button className="bg-green-600 text-white px-4 py-2 rounded hover:bg-green-700 flex items-center">
                          <Mail className="h-4 w-4 mr-2" />
                          Send Email
                        </button>
                        <button className="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700 flex items-center">
                          <Download className="h-4 w-4 mr-2" />
                          Download PDF
                        </button>
                      </div>
                    </div>
                    <QuotationPreview quotation={selectedInquiry} />
                  </div>
                )}
              </div>

              {/* Quotation Form Modal */}
              {showQuotationForm && (
                <div className="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-4 z-50">
                  <div className="bg-white rounded-lg max-w-4xl w-full max-h-screen overflow-y-auto">
                    <div className="p-6">
                      <div className="flex justify-between items-center mb-4">
                        <h3 className="text-lg font-semibold">Create Quotation</h3>
                        <button
                          onClick={() => setShowQuotationForm(false)}
                          className="text-gray-400 hover:text-gray-600"
                        >
                          ×
                        </button>
                      </div>
                      
                      <div className="space-y-4">
                        <div className="grid grid-cols-2 gap-4">
                          <div>
                            <label className="block text-sm font-medium text-gray-700">Quotation No</label>
                            <input
                              type="text"
                              value={generateQuotationNumber()}
                              disabled
                              className="mt-1 block w-full border-gray-300 rounded-md shadow-sm bg-gray-100"
                            />
                          </div>
                        </div>

                        <div>
                          <label className="block text-sm font-medium text-gray-700 mb-2">Items</label>
                          <div className="overflow-x-auto">
                            <table className="min-w-full border border-gray-300">
                              <thead>
                                <tr className="bg-gray-50">
                                  <th className="border border-gray-300 px-4 py-2 text-left">Description</th>
                                  <th className="border border-gray-300 px-4 py-2 text-left">Qty</th>
                                  <th className="border border-gray-300 px-4 py-2 text-left">Unit Price</th>
                                  <th className="border border-gray-300 px-4 py-2 text-left">Total</th>
                                  <th className="border border-gray-300 px-4 py-2 text-left">Lead Time</th>
                                </tr>
                              </thead>
                              <tbody>
                                {quotationItems.map((item, index) => (
                                  <tr key={index}>
                                    <td className="border border-gray-300 px-4 py-2">
                                      <input
                                        type="text"
                                        value={item.description}
                                        onChange={(e) => {
                                          const newItems = [...quotationItems];
                                          newItems[index].description = e.target.value;
                                          setQuotationItems(newItems);
                                        }}
                                        className="w-full border-0 focus:ring-0"
                                      />
                                    </td>
                                    <td className="border border-gray-300 px-4 py-2">
                                      <input
                                        type="number"
                                        value={item.qty}
                                        onChange={(e) => {
                                          const newItems = [...quotationItems];
                                          newItems[index].qty = parseInt(e.target.value) || 0;
                                          newItems[index].total = newItems[index].qty * newItems[index].unitPrice;
                                          setQuotationItems(newItems);
                                        }}
                                        className="w-full border-0 focus:ring-0"
                                      />
                                    </td>
                                    <td className="border border-gray-300 px-4 py-2">
                                      <input
                                        type="number"
                                        step="0.01"
                                        value={item.unitPrice}
                                        onChange={(e) => {
                                          const newItems = [...quotationItems];
                                          newItems[index].unitPrice = parseFloat(e.target.value) || 0;
                                          newItems[index].total = newItems[index].qty * newItems[index].unitPrice;
                                          setQuotationItems(newItems);
                                        }}
                                        className="w-full border-0 focus:ring-0"
                                      />
                                    </td>
                                    <td className="border border-gray-300 px-4 py-2">
                                      {item.total.toFixed(2)}
                                    </td>
                                    <td className="border border-gray-300 px-4 py-2">
                                      <input
                                        type="text"
                                        value={item.leadTime}
                                        onChange={(e) => {
                                          const newItems = [...quotationItems];
                                          newItems[index].leadTime = e.target.value;
                                          setQuotationItems(newItems);
                                        }}
                                        className="w-full border-0 focus:ring-0"
                                      />
                                    </td>
                                  </tr>
                                ))}
                              </tbody>
                            </table>
                          </div>
                        </div>

                        <div className="flex justify-end space-x-4">
                          <button
                            onClick={() => setShowQuotationForm(false)}
                            className="px-4 py-2 text-gray-700 bg-gray-200 rounded hover:bg-gray-300"
                          >
                            Cancel
                          </button>
                          <button
                            onClick={saveQuotation}
                            className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
                          >
                            Create Quotation
                          </button>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
              )}

              {/* Customer Form Modal */}
              {showCustomerForm && (
                <div className="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-4 z-50">
                  <div className="bg-white rounded-lg max-w-2xl w-full">
                    <div className="p-6">
                      <div className="flex justify-between items-center mb-4">
                        <h3 className="text-lg font-semibold">Add New Customer</h3>
                        <button
                          onClick={() => setShowCustomerForm(false)}
                          className="text-gray-400 hover:text-gray-600"
                        >
                          ×
                        </button>
                      </div>
                      
                      <form onSubmit={(e) => {
                        e.preventDefault();
                        const formData = new FormData(e.target);
                        addCustomer({
                          name: formData.get('name'),
                          address: formData.get('address'),
                          telephone: formData.get('telephone'),
                          email: formData.get('email'),
                          reference: formData.get('reference')
                        });
                      }}>
                        <div className="space-y-4">
                          <div>
                            <label className="block text-sm font-medium text-gray-700">Company Name</label>
                            <input
                              type="text"
                              name="name"
                              required
                              className="mt-1 block w-full border-gray-300 rounded-md shadow-sm focus:ring-blue-500 focus:border-blue-500"
                            />
                          </div>
                          <div>
                            <label className="block text-sm font-medium text-gray-700">Address</label>
                            <textarea
                              name="address"
                              required
                              rows={3}
                              className="mt-1 block w-full border-gray-300 rounded-md shadow-sm focus:ring-blue-500 focus:border-blue-500"
                            />
                          </div>
                          <div className="grid grid-cols-2 gap-4">
                            <div>
                              <label className="block text-sm font-medium text-gray-700">Telephone</label>
                              <input
                                type="text"
                                name="telephone"
                                required
                                className="mt-1 block w-full border-gray-300 rounded-md shadow-sm focus:ring-blue-500 focus:border-blue-500"
                              />
                            </div>
                            <div>
                              <label className="block text-sm font-medium text-gray-700">Email</label>
                              <input
                                type="email"
                                name="email"
                                required
                                className="mt-1 block w-full border-gray-300 rounded-md shadow-sm focus:ring-blue-500 focus:border-blue-500"
                              />
                            </div>
                          </div>
                          <div>
                            <label className="block text-sm font-medium text-gray-700">Reference</label>
                            <input
                              type="text"
                              name="reference"
                              className="mt-1 block w-full border-gray-300 rounded-md shadow-sm focus:ring-blue-500 focus:border-blue-500"
                            />
                          </div>
                        </div>

                        <div className="flex justify-end space-x-4 mt-6">
                          <button
                            type="button"
                            onClick={() => setShowCustomerForm(false)}
                            className="px-4 py-2 text-gray-700 bg-gray-200 rounded hover:bg-gray-300"
                          >
                            Cancel
                          </button>
                          <button
                            type="submit"
                            className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
                          >
                            Add Customer
                          </button>
                        </div>
                      </form>
                    </div>
                  </div>
                </div>
              )}
            </div>
          );
        };

        ReactDOM.render(<EnergibrideERP />, document.getElementById('root'));
    </script>
</body>
</html>Customer</label>
                            <input
                              type="text"
                              value={customers.find(c => c.id === selectedInquiry?.customerId)?.name || ''}
                              disabled
                              className="mt-1 block w-full border-gray-300 rounded-md shadow-sm bg-gray-100"
                            />
                          </div>
                          <div>
                            <label className="block text-sm font-medium text-gray-700">
